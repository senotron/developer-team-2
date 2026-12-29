# Komanda Qaydaları (Team Rules)

Bu sənəd **Developer Team 02** komandasının Git, GitHub və ümumi iş prinsiplərini müəyyən edir.

## 1. Branch Strategiyası
- `main` branch-inə birbaşa dəyişiklik (`commit` və ya `push`) edilmir.
- Hər yeni tapşırıq və ya fayl dəyişikliyi üçün ayrıca `feature/<ad-soyad>` və ya `feature/<movzu>` formatında branch yaradılır.
- Yeni işə başlamazdan əvvəl `main` branch-i `git pull origin main` ilə yenilənir.

## 2. Commit Qaydaları
- Hər bir dəyişiklik kiçik, aydın və məntiqi hissələrə bölünür.
- Commit mesajları qısa, konkret və nə edildiyini izah edən formada yazılır (məsələn: `Add team rules`, `Update README with repository structure`).
- Eyni commit-də bir-biri ilə əlaqəsiz dəyişikliklər qarışdırılmır.

## 3. Pull Request və Yoxlama (Code Review)
- Bütün dəyişikliklər `main` branch-inə yalnız **Pull Request (PR)** vasitəsilə birləşdirilir.
- PR açılarkən görülən işlərin qısa təsviri yazılır.
- Komanda işində hər PR ən azı bir digər üzv tərəfindən yoxlanılıb təsdiqlənməlidir (fərdi icra zamanı özünü-yoxlama rəyi qeyd edilərək merge olunur).
- Merge zamanı yaranan konfliktlər diqqətlə həll edilir və əsas məzmunun pozulmadığı yoxlanılır.

## 4. Təhlükəsizlik və Məxfilik
- Repository-də şəxsi telefon nömrəsi, parol, API açarı və digər həssas məlumatlar paylaşılmır.
- Yalnız layihəyə aid fayllar izlənilir və lazımsız müvəqqəti fayllar commit edilmir.

## 5. Əməkdaşlıq və Məsuliyyət
- Vəzifələr aydın şəkildə bölüşdürülür və son tarixlərə (deadline) əməl olunur.
- Qarşılaşılan çətinliklər vaxtında qeyd edilir və birlikdə həll yolu axtarılır.
