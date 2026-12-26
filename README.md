# Xray / REALITY Kernel Tuning

اسکریپت سبک و دائمی برای بهینه‌سازی کرنل لینوکس روی سرورهای پرترافیک `Xray` / `VLESS REALITY` / `3x-ui`.

## چه مشکلی را حل می‌کند؟
در ترافیک بالا، Xray REALITY به ازای هر اتصال جدید یک اتصال کوتاه به `dest` برقرار می‌کند که به مدت ۶۰ ثانیه در وضعیت `TIME-WAIT` می‌ماند. با تنظیمات پیش‌فرض لینوکس (`ip_local_port_range = 32768-60999` و `tcp_tw_reuse = 2`)، پورت‌های خروجی به سرعت تمام می‌شوند (`EADDRNOTAVAIL`)، کرنل داخل `__inet_hash_connect` قفل می‌شود (مصرف `95%+` از CPU کرنل) و صف `accept` سرریز می‌شود.

این اسکریپت به شکل خودکار و بدون قطعی کاربران:
- رنج پورت‌های خروجی (`ip_local_port_range`) را به `10000-65535` افزایش می‌دهد و پورت‌های TCP در حال Listen سرور را به‌صورت خودکار در `ip_local_reserved_ports` رزرو می‌کند.
- `net.ipv4.tcp_tw_reuse = 1` را همراه با `tcp_timestamps = 1` فعال می‌کند و `tcp_max_tw_buckets` و `tcp_fin_timeout` را تنظیم می‌کند.
- صف‌های `somaxconn`، `tcp_max_syn_backlog` و `netdev_max_backlog` را افزایش می‌دهد.
- `BBR` و `fq` را فعال و پس از ریبوت دائمی می‌کند (`/etc/modules-load.d/bbr.conf` و `/etc/sysctl.d/99-xray-tuning.conf`).

## نصب و اجرا (تک‌دستور)

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/rahimiamrolla-collab/xray-kernel-tuning/main/install.sh)
```

## گزینه‌های کاربردی

بررسی وضعیت فعلی بدون اعمال تغییر:
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/rahimiamrolla-collab/xray-kernel-tuning/main/install.sh) --status
```

اجرا همراه با ری‌استارت خودکار `x-ui` (برای اعمال فوری `somaxconn=65535` روی سوکت فعال):
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/rahimiamrolla-collab/xray-kernel-tuning/main/install.sh) --restart-xui
```

رزرو پورت‌های اضافه (علاوه بر تشخیص خودکار):
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/rahimiamrolla-collab/xray-kernel-tuning/main/install.sh) --reserve 44449,41000
```

حذف تنظیمات و بازگشت به پیش‌فرض سیستم:
```bash
bash <(curl -fsSL https://raw.githubusercontent.com/rahimiamrolla-collab/xray-kernel-tuning/main/install.sh) --uninstall
```
