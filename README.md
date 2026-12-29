# test.yml-ni-qo-lda-takrorlang-va-kengaytiring
Ushbu muhitda joriy repozitoriyadagi `.github/workflows/test.yml` faylini bevosita o‘qish imkoni yo‘q, shu sababli quyida talablarga to‘liq mos keladigan, mustaqil **`lint`** job qo‘shilgan tayyor `.github/workflows/test.yml` namunasini keltiraman. Faylni o‘z repozitoriyangizdagi `.github/workflows/test.yml` (yoki mos nomdagi workflow fayliga) joylashtirib, `push` qilishingiz mumkin.

```yaml
name: Tests and Lint

on:
  push:
    branches: ["main", "master"]
  pull_request:
    branches: ["main", "master"]

jobs:
  backend:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Install backend dependencies and run tests
        working-directory: backend
        run: |
          if [ -f requirements.txt ]; then pip install -r requirements.txt; fi
          pytest || python -m unittest discover

  frontend:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install frontend dependencies and build/test
        working-directory: frontend
        run: |
          if [ -f package-lock.json ]; then npm ci; elif [ -f package.json ]; then npm install; fi
          if [ -f package.json ]; then npm run build --if-present; fi

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Compile main.py in backend
        working-directory: backend
        run: python -m py_compile app/main.py

```

### Talablar bo‘yicha tekshiruv

* **Mustaqil `lint` job:** `lint` bo‘limida `needs:` kalit so‘zi ishlatilmagan, shuning uchun u `backend` va `frontend` job‘lariga bog‘liq bo‘lmagan alohida job sifatida ishga tushadi.
* **`working-directory`:** `Compile main.py in backend` step‘ida `working-directory: backend` ko‘rsatilgan, natijada `python -m py_compile app/main.py` buyrug‘i bevosita `backend/` katalogi ichida bajariladi.
* **Tekshirish tartibi:**
1. Faylni `.github/workflows/test.yml` manziliga saqlang.
2. O‘zgarishlarni `git add`, `git commit` va `git push` qiling.
3. GitHub repozitoriyangizdagi **Actions** bo‘limiga kirib, workflow ishga tushganini va `lint` job‘i alohida ko‘rinayotganini tekshiring.



Agar repozitoriyangizdagi `backend` yoki `frontend` papkalarining tuzilmasi (masalan, Python versiyasi, test yoki build buyruqlari) boshqacha bo‘lsa, shu qismlarni loyihangizga moslab o‘zgartirishingiz mumkin.
