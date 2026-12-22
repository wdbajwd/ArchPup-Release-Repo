# 🐾 ArchPup

![archpup-logo](https://githubusercontent.com)

> **The speed and frugal footprint of Puppy Linux meets the Arch Linux ecosystem.**

**ArchPup** is a modern, lightweight Linux distribution built for speed, low RAM usage, and simplicity—combining Puppy-style live/frugal workflows with Arch Linux package management.

---

## ✨ Highlights

* **⚡ Ultra-Lightweight:** Runs fast even on older or low-spec hardware with minimal memory overhead.
* **📦 Arch Package Ecosystem:** Access standard Arch Linux tools and repositories via `pacman`.
* **💾 Frugal-Friendly:** Designed for live USB boots, RAM-resident sessions, and clean persistence.
* **🛠️ Simple Build System:** Reproducible ISO generation powered by `build.sh` and automated GitHub Actions builds.

---

## 📥 Download

Grab the latest bootable `.iso` from the **[Releases](https://github.com)** page.

### Quick Boot (USB)
Flash the `.iso` to a USB drive using tools like **Rufus**, **BalenaEtcher**, or `dd`:

```bash
sudo dd if=archpup.iso of=/dev/sdX bs=4M status=progress oflag=sync
```
*(Replace `/dev/sdX` with your actual USB device—double-check with `lsblk` first!)*

---

## 🔨 Building from Source

Want to customize or build your own ISO locally?

```bash
git clone https://github.com
cd ArchPup-Release-Repo
chmod +x build.sh
sudo ./build.sh
```

*(Automated builds also run via `.github/workflows` on every update.)*

---

## 🗺️ Roadmap & Feedback

* [x] Core system & bootable ISO
* [x] Full release repository migration
* [x] Expanded pre-installed app suite & community `.pet`/Arch integration
* [ ] User-submitted hardware compatibility reports

Found a bug or have a feature request? Open an **[Issue](https://github.com)** or drop a discussion post!

---

## 📄 License

Distributed under the terms specified in the [LICENSE](LICENSE) file.



