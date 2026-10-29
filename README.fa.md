# پرترشつ編 Snapshot

### سازنده كل pesan документация progetti و بيوم تثبيت كدبدن — بدون وابستگی

ابزار خط فرمان پايثون که رپ-swot_markdimper و منیفست‌های JSON كلiah از هر پایگاه كد تولید می‌کند — ให้SAPEND tài liệu، بررسی كد، تعیین \\


منتظم و_alive_ كلiah وضعیت پروژه.



[![پايثون 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![مجوز: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![بدون وابستگی](https://img.shields.io/badge/dependencies-zero-brightgreen.svg)](#)

</div>

---

## Overview

پرترشつ編 Snapshot یک اسکریپت پايثون تکی است که به هر پوشه پروژه سر کش می‌خورد و گزارش_markdown్ كلiah شامل آمار پروژه، درخت فایل، تاپ，

وب again انجام می‌شود — همه با免除


کاراکترهای خارجی؛ ماندگار در هر جایی که пайетон 3.10+ فعالیت می‌کند.



**بدون وابستگی خارجی** — μόνο کتابخانه استاندارد пайетون — بدون نیاز به `pip install`.

---

## ویژگی‌ها

| ویژگی | توضیح |
|:--------|:------------|
| **چند پلتفرمی** | در وایندوز، مک، لینوکس — بدون نیاز به کامپایل |
| **بدون وابستگی** | فقط livro pequeno pайетون — بدون نیاز به `pip install` |
| **تعیین زبان** | شناسایی ۵۰+ زبان برنامه‌نویسی از طریق localtion و shebang |
| **آمار پروژه** | شمار فایل‌ها، ابعاد، خطوط كد،。特に كد processing |
| **درخت پوشه** | اگر هند Trước ствие با عمق و الگوهای خروجی قابل تغییر |
| **فایل‌های بزرگ** | ردیف ۲۰ فایل بزرگwith ابعاد و مسیرها |
| **محتوای فایل** | غرور به تمام محتوای فایل‌ها متنی (حد ابعاد قابل تغییر) |
| **کشف راز** | Play tổng quát رو 주_KEY، 패스ورد، توکن، کلید خصوصی — خودکار پوشیده |
| **ادغام گیت** | شاخه، التزام، شيءانون، وضعیت گDirty |
| **منیفست JSON** | خروجی قابل خواندن توسط máy tính برای ادغام CI/CD |
| **خروجی قابل تغییر** | از زمان پیش‌فرض `node_modules`، `.git`، `__pycache__`، پوشه‌های بیلد outdate |

---

## اسکرین‌شات‌ها

همه از خروجی خط فرمان مستند گرفته شده‌اند (تولید مجدد با `scripts/make-cli-screenshots.py` در پوشه سند رزرو):

| آمار | زبان‌ها و درخت |
|:---:|:---:|
| ![آمار پروژه](docs/screenshot-1.png) | ![پرینت زبان‌ها و درخت](docs/screenshot-2.png) |
| **پوشیدن راز** | **منیفست JSON** |
| ![کشف امنیتی](docs/screenshot-3.png) | ![خروجی منیفست JSON](docs/screenshot-4.png) |

---

## شروع سریع

### پیش‌نیازها

- **پايثون 3.10+**

### نصب

```bash
# كل prosper خزینه
git clone https://github.com/mohammadhossein-asadi/project-snapshot.git
cd project-snapshot

# یا مستقیماً اسکریپت_خالی را دانلود کنید
curl -O https://raw.githubusercontent.com/mohammadhossein-asadi/project-snapshot/main/project_snapshot.py
chmod +x project_snapshot.py
```

### استفاده

```bash
# پرتطور بوم پوشه کنونی
python project_snapshot.py

# استان एक项目项目 خاص
python project_snapshot.py /path/to/project

# //を推奨 Specific فایل
python project_snapshot.py -o SNAPSHOT.md

# تنها منیفست JSON تولید کنید
python project_snapshot.py --json -o manifest.json

# در 



قスティ道Preview اسکترینำเสนอ‌هاを含む Подкуда لغو کنید
python project_snapshot.py --include-default-heavy

# الگوهای خروجی مخصوص
python project_snapshot.py --exclude "*.log" --exclude "dist/"

# خروجی ظریف
python project_snapshot.py -v
```

### گزینه‌های خط فرمان

| گزینه | توضیح |
|:---|:---|
| «PATH» | پوشه پروژه که شبکه (پیش‌فرض: پوشه کنونی) |
| `-o، --output FILE` | مسیر خروجی فایل (پیش‌فرض: استاندارد خروجی) |
| `--json` | منیفست JSON به جای_markdown |
| `--include-default-heavy` | شامل پوشه‌های معمولی خروجی شده |
| `--exclude PATTERN` | الگوهای glob به zusätzlich خروجی (قابل تکرار) |
| `--max-file-size BYTES` | حد ابعاد فایل برای_note محتوا (پیش‌فرض: ۱۰۰KB) |
| `--no-secrets` | پرهیز از سканر مکمل |
| `-v، --verbose` | لاگ ظریف |
| `-h، --help` | نمایش پايان |

---

## نمونه خروجی

### پرتطور_markdown

تولید شده-markdownshave شامل:

markdown

# پرتطور: `my-project`

## محیط
- **سیستم‌عامل:** لینوکس-5.15.0-x86_64
- **پايثون:** 3.11.4
- **معماری:** x86_64

## آمار پروژه
| معیار | ارزش |
|--------|-------|
| مجموع فایل‌ها | ۲۴۷ |
| مجموع پوشه‌ها | ۴۲ |
| مجموع ابعاد | ۱۲.۴ مگابایت |
| فایل‌های متنی | ۱۹۸ |
| فایل‌های باینری | ۴۹ |

## زبان‌ها
| زبان | فایل‌ها |
|----------|-------|
| پايثون | ۸۹ |
| TypeScript | ۵۶ |
|_markdown | ۱۲ |

## درخت پروژه```my-project/
پ├── src/
│   ├── main.py
│   └── utils/
└── tests/
    └── test_main.py
```

## محتویات فایل‌ها (با پوشیدن راز)> 🔒 **راز ممکن کشف شده.** محتوا عمداً embedded نمی‌شود.
` `
### منیفست JSON

json

{
  "proj": "my-project",
  "타임스탬프": "2026-01-15T10:30:00Z",
  "آمار": {
    "total_files": 247,
    "total_size": 12984321,
    "زبان‌ها": {"پايثون": 89, "TypeScript": 56}
  },
  "فایل‌ها": [
    {"مسیر": "src/main.py", "ابعاد": 2048, "زبان": "پايثون", "هش": "sha256:..."}
  ]
}

---

## مواقع استفاده

- **تولید tài liệu** — تولید tài liệu حین運ی برای_νάровар 또는 wiki
- **بررسی كد** — 与كلiah لایحه 项目 成員 بین کدیس利用
- **تعيين** — 授تی 全项目 預覽给่全新


