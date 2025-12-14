# MyProject - Genişləndirilmiş Django Layihəsi

Bu layihə, sizin tələblərinizə uyğun olaraq hazırlanmış və aşağıdakı əsas funksiyaları özündə birləşdirən bir Django tətbiqidir:

1.  **Haqqımızda (About) Bölməsinin Admin Paneldən İdarə Edilməsi**
2.  **Sorğu (Polls) Tətbiqinin İnteqrasiyası**
3.  **Məqalə (Article) Tətbiqi:** "Comment", "Like", "Favourite" və "Oxunma Sayı" (View Count) funksiyaları ilə.

## Qurulum

1.  **Sanal Mühit Yaratmaq və Aktivləşdirmək:**
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```

2.  **Lazımi Paketləri Yükləmək:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Verilənlər Bazasının Köçlərini (Migrations) Tətbiq Etmək:**
    ```bash
    python manage.py migrate
    ```

4.  **Super İstifadəçi Yaratmaq (Admin Paneli üçün):**
    ```bash
    python manage.py createsuperuser
    # Qeyd: Layihənin ilkin qurulumunda 'admin' istifadəçisi və 'admin' şifrəsi ilə avtomatik yaradılmışdır.
    ```

5.  **İnkişaf Serverini Başlatmaq:**
    ```bash
    python manage.py runserver
    ```

## İstifadə

Layihə işə düşdükdən sonra aşağıdakı ünvanları ziyarət edə bilərsiniz:

*   **Admin Paneli:** `http://127.0.0.1:8000/admin/`
    *   Giriş: `admin` / `admin`
    *   **About Content:** "Haqqımızda" məzmununu idarə etmək üçün.
    *   **Questions:** Yeni sorğular yaratmaq üçün.
    *   **Articles:** Yeni məqalələr əlavə etmək və şərhləri, bəyənmələri izləmək üçün.

*   **Haqqımızda (About) Səhifəsi:** `http://127.0.0.1:8000/about/`

*   **Sorğular (Polls) Səhifəsi:** `http://127.0.0.1:8000/polls/`

*   **Məqalələr (Articles) Səhifəsi:** `http://127.0.0.1:8000/articles/`

## Əsas Funksiyalar

| Funksiya | Tətbiq | İdarəetmə |
| :--- | :--- | :--- |
| **Haqqımızda Məzmunu** | `about` | Admin Paneli (About Content) |
| **Sorğular** | `polls` | Admin Paneli (Questions) |
| **Məqalə Məzmunu** | `article` | Admin Paneli (Articles) |
| **Oxunma Sayı** | `article` | Avtomatik artırılır (Article Detail səhifəsində) |
| **Bəyənmə (Like)** | `article` | Article Detail səhifəsində (Giriş tələb olunur) |
| **Seçilmiş (Favourite)** | `article` | Article Detail səhifəsində (Giriş tələb olunur) |
| **Şərh (Comment)** | `article` | Article Detail səhifəsində (Giriş tələb olunur) |

**Qeyd:** "Like", "Favourite" və "Comment" funksiyaları istifadəçinin daxil olmasını (login) tələb edir. Sadəlik üçün, məqalə səhifəsində admin panelinə giriş linki verilmişdir. Real layihədə istifadəçi qeydiyyatı/giriş sistemi qurulmalıdır.
