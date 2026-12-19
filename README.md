# Latihan Automasi CI/CD

Repository praktikum Standarisasi Coding Pertemuan 12 dengan pre-commit hook (Ruff), GitHub Actions CI, branch protection, dan coverage gate minimal 80%.

## Menjalankan Secara Lokal
- Aktifkan virtual environment: `.\venv\Scripts\Activate.ps1`
- Lint: `ruff check .`
- Cek format: `black --check .`
- Test & coverage: `pytest --cov=main --cov-fail-under=80`

## Ringkasan Pipeline CI (`.github/workflows/ci.yml`)
1. Checkout kode & setup Python 3.11 dengan cache pip
2. Instalasi dependensi dari `requirements.txt`
3. Linting dengan Ruff dan cek format dengan Black
4. Pengujian unit pytest dengan threshold coverage minimal **80%**