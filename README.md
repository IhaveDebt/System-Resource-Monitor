use anyhow::Result;
use clap::Parser;
use crossterm::{cursor, execute, terminal};
use humantime::format_duration;
use std::{io::{stdout, Write}, thread, time::Duration};
use sysinfo::{CpuExt, System, SystemExt};

#[derive(Parser, Debug)]
#[command(name="sysmon", about="Simple system monitor (CPU, RAM, uptime, processes)")]
struct Args {
    /// Refresh interval in ms
    #[arg(short, long, default_value_t = 1000)]
    interval: u64,
}

fn main() -> Result<()> {
    let args = Args::parse();
    let mut sys = System::new_all();
    let mut out = stdout();

    terminal::enable_raw_mode()?;
    execute!(out, terminal::EnterAlternateScreen)?;
    loop {
        sys.refresh_all();

        let total_mem = sys.total_memory();
        let used_mem = sys.used_memory();
        let mem_pct = (used_mem as f64 / total_mem as f64) * 100.0;

        let avg_cpu = sys.cpus().iter().map(|c| c.cpu_usage() as f64).sum::<f64>() / sys.cpus().len().max(1) as f64;
        let procs = sys.processes().len();
        let uptime = Duration::from_secs(sys.uptime());

        // clear + draw
        execute!(
            out,
            terminal::Clear(terminal::ClearType::All),
            cursor::MoveTo(0, 0)
        )?;

        writeln!(out, "sysmon — refresh: {} ms", args.interval)?;
        writeln!(out, "────────────────────────────────────────")?;
        writeln!(out, "CPU avg:      {:>5.1} %", avg_cpu)?;
        writeln!(out, "Memory:       {:>5.1} %  ({:.1} / {:.1} GiB)",
            mem_pct,
            used_mem as f64 / (1024.0 * 1024.0),
            total_mem as f64 / (1024.0 * 1024.0)
        )?;
        writeln!(out, "Processes:    {}", procs)?;
        writeln!(out, "Uptime:       {}", format_duration(uptime))?;
        writeln!(out, "CPUs:")?;
        for (i, cpu) in sys.cpus().iter().enumerate() {
            writeln!(out, "  CPU {:02}: {:>5.1} %", i, cpu.cpu_usage())?;
        }
        writeln!(out, "\nPress Ctrl+C to exit.")?;
        out.flush()?;

        // sleep or break on Ctrl+C
        for _ in 0..(args.interval / 50).max(1) {
            if crossterm::event::poll(Duration::from_millis(50))? {
                if let crossterm::event::Event::Key(k) = crossterm::event::read()? {
                    if k.code == crossterm::event::KeyCode::Char('c') && k.modifiers.contains(crossterm::event::KeyModifiers::CONTROL) {
                        cleanup()?;
                        return Ok(());
                    }
                }
            }
        }
    }
}

fn cleanup() -> Result<()> {
    terminal::disable_raw_mode()?;
    execute!(stdout(), terminal::LeaveAlternateScreen)?;
    Ok(())
}
