# Troubleshooting

## Windows says "Windows protected your PC"

The setup file is not code-signed yet. If you downloaded it from this repository, choose **More info**, then **Run anyway**. You can [check the SHA-256](INSTALLATION.md#check-the-download) first. Do not turn off SmartScreen or your antivirus.

## Setup stops during a download

Run the setup again and choose the **same folder**. Finished downloads are reused. If it keeps stopping:

1. Check you have the free space setup asks for.
2. Check the connection. Work and school networks often block large downloads or huggingface.co.
3. Look in `data\logs` in the installation folder and [report the message](https://github.com/ABritishGameDev/inertis-voice-studio-releases/issues/new?template=bug-report.yml).

## "Not enough space"

Choose a folder on another local drive. To move an existing installation, use **Settings > Move installation to another drive**.

## The app does not start

1. Run `Repair.bat` in the installation folder. It checks the parts again and keeps your voices, projects and settings.
2. If that fails, run `Launch-Console.bat` to see the message.
3. The log is `data\logs\startup.log`.

## "Speech models not installed yet"

Setup did not finish. Run it again with the same folder, or run `Repair.bat`.

## Generation is very slow

- Without a supported NVIDIA card, the processor does the work. Tens of seconds for a short line is normal.
- Open **Settings > Hardware optimisation** to see what is being used, then choose **Recheck and optimise**.
- Close games and other programs that use the graphics card or a lot of memory.
- Plug in a laptop. Voice Studio does less on battery.

## "Less than 4 GiB of system RAM is currently available"

Close other programs and try again. Processor-only generation needs several gigabytes of free memory.

## The voice is not what I described

- Say one thing at a time: age, tone, accent, pace, mood.
- Generate again. Results vary.
- When you get one you like, choose **Save as voice**, then use the saved voice for the rest of the lines.

## The voice changes from line to line

Designing a voice makes a new one each time. Save it, then switch to **Use a reference voice**, or choose **Use voice** in the Voice library.

## No sound

Open **Settings > Audio devices** and choose your speakers. Restart Voice Studio if you have just connected them.

## Still stuck?

[Report it](https://github.com/ABritishGameDev/inertis-voice-studio-releases/issues/new?template=bug-report.yml). Please leave out private scripts and recordings.
