# Palm-Rejection Driver

A learned palm-rejection layer for Linux touchpads. A small neural network sorts every
contact into **finger** or **palm**, and palm contacts are hidden from the desktop so they
can't cause stray cursor jumps or accidental clicks.

## Why

Built-in palm rejection mostly relies on contact size and fixed rules. Many touchpads don't
report contact size at all. This project learns to spot palms from where a contact lands,
how it moves, how long it stays, what other contacts are doing, and whether you're typing.
It also uses size and pressure when a touchpad reports them.

## How it works

```
real touchpad ──grab──▶ contact tracker ──▶ features ──▶ classifier (PyTorch)
                                                              │
                        desktop ◀── libinput ◀── virtual touchpad (uinput)
                                                 palms re-tagged as MT_TOOL_PALM
```

- **Userspace driver.** It takes exclusive access to the touchpad through evdev and re-emits events through a
  virtual device. No kernel module is needed.
- **Device-agnostic.** It finds the touchpad by its capabilities rather than by model, and
  handles optional axes (size and pressure) with masks.
- **Works with libinput.** Palm contacts are re-tagged as palms and passed on rather than dropped, so
  libinput's own logic ignores them.

## Deliverables

- **Live visualizer:** a window showing contacts on the touchpad, with fingers in green and palms in red.
- **Evaluation graphs:** accidental clicks per minute of typing, confusion matrices,
  precision–recall, and the accuracy-versus-latency trade-off. Results are compared against raw input, the firmware palm flag
  and a rule-based filter.

## Setup

Requires Linux and Python 3.12+.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Your user needs access to the input devices and to `/dev/uinput`:

```bash
sudo usermod -aG input $USER
echo 'KERNEL=="uinput", GROUP="input", MODE="0660"' | sudo tee /etc/udev/rules.d/99-uinput.rules
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Log out and back in for the group change to take effect.

## Status

🚧 In development. Planned phases: raw input → contact tracker → data collection →
model → driver → visualizer → evaluation.
