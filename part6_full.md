# Part 6 – Static Files (Django Tutorial)

Bu hissə Django dərsliyinin Part 6 - **Statik fayllar** hissəsinin tam izahıdır. Burada layihənizə CSS, şəkillər və JavaScript kimi statik resursların necə əlavə olunacağını öyrənəcəksiniz.

---

## 1. Statik fayllar nədir?
Statik fayllar — şəkillər, CSS, JavaScript və s. — server tərəfindən yaradılan HTML-dən ayrıdır və brauzer tərəfindən dəyişdirilmədən yüklənir. Django bu faylları "static files" adlandırır.

## 2. App daxilində `static` qovluğu yaratmaq
Hər bir tətbiq üçün adlandırılmış namespace ilə `static` qovluğu yaratmaq tövsiyə olunur. Məsələn `polls` tətbiqi üçün belə struktur:

```
polls/
    static/
        polls/
            style.css
            images/
                background.png
```

Qovluqda ikinci `polls/` alt qovluğu fayl adlarının toqquşmasının qarşısını alacaq.

## 3. `style.css` nümunəsi
`polls/static/polls/style.css` faylına aşağıdakı kimi sadə qayda əlavə edin:

```css
/* polls/static/polls/style.css */
li a {
    color: green;
}

body {
    background: white url("images/background.png") no-repeat;
}
```

**Diqqət:** statik faylların öz içində `{% static %}` şablon tag-i işləməyəcək, ona görə faylları bir-birinə nisbətən adlandırın (məs. `images/background.png`).

## 4. Şablonlarda statik faylları istifadə etmək
`polls/templates/polls/index.html` faylının başlanğıcına aşağıdakı sətri əlavə edin:

```django
{% load static %}
<link rel="stylesheet" href="{% static 'polls/style.css' %}">
```

`{% static %}` tag-i faylın tam URL-sini yaradır (məsələn, `/static/polls/style.css`).

## 5. Layihə səviyyəsində statik qovluq
İstəsəniz layihə kökündə ümumi statik qovluq yarada və onu `settings.py`-də qeyd edə bilərsiniz:

```python
# settings.py
STATIC_URL = '/static/'
STATICFILES_DIRS = [ BASE_DIR / 'static' ]
# Deployment üçün:
# STATIC_ROOT = BASE_DIR / 'staticfiles'
```

`STATICFILES_DIRS` yerli inkişaf üçün əlavə qovluqları göstərəcək.

## 6. Production: `collectstatic`
Production mühitində bütün tətbiqlərin statik fayllarını tək bir qovluğa toplamaq məsləhətdir. `settings.py`-də `STATIC_ROOT` göstərdikdən sonra:

```bash
python manage.py collectstatic
```

Bu əmr bütün statik faylları `STATIC_ROOT` qovluğuna yığacaq. Production server (nginx, Apache və s.) bu qovluğu xidmət edəcək.

## 7. `django.contrib.staticfiles`
Django `AppDirectoriesFinder` vasitəsilə hər tətbiqin `static/` alt qovluğunu tapır. Adətən heç bir əlavə konfiqurasiya olmadan inkişaf serverində (`runserver`) statik fayllar işləyir.

## 8. Qısa məsləhətlər və səhvlər
- Hər tətbiq üçün namespacing (`polls/style.css`) istifadə edin.
- Static faylda `{% static %}` istifadə etməyin; onun yerinə nisbətən yollar istifadə edin.
- Deployment üçün `STATIC_ROOT` və `collectstatic` istifadə edilməlidir.

---

## Fayl və kod nümunələri
- `polls/static/polls/style.css` (yuxarıda göstərilib)
- `polls/templates/polls/index.html` daxilində `{% load static %}` və `<link>`

---

Bu faylı GitHub-a `.md` olaraq yerləşdirə bilərsiniz.
