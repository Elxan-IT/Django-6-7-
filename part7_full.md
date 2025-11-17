# Part 7 – Customizing the Admin Site (Django Tutorial)

Bu hissədə Django admin panelini necə fərdiləşdirəcəyinizi öyrənəcəksiniz. Admin Django-nun avtomatik yaradılmış idarəetmə interfeysidir və tətbiqlərinizi rahat idarə etməyə imkan verir.

---

## 1. Modeli admin-ə qeydiyyata almaq
Ən sadə halda `admin.py` daxilində modeli qeydiyyatdan keçirin:

```python
# polls/admin.py
from django.contrib import admin
from .models import Question

admin.site.register(Question)
```

Bu, `Question` modelini admin saytında göstərər.

## 2. `ModelAdmin` sinifindən istifadə etmək
`ModelAdmin`-i genişləndirərək admin görünüşünü daha faydalı etmək olar:

```python
from django.contrib import admin
from .models import Question

class QuestionAdmin(admin.ModelAdmin):
    list_display = ('question_text', 'pub_date', 'was_published_recently')
    search_fields = ('question_text',)
    list_filter = ('pub_date',)

admin.site.register(Question, QuestionAdmin)
```

- `list_display` — admin siyahısında görünəcək sahələr
- `search_fields` — axtarış üçün istifadə olunan sahələr
- `list_filter` — sağ tərəfdə filtr kimi görünəcək sahələr

## 3. Inline modellər (related modeli admin-ə daxil etmək)
`Choice` modelinin `Question` ilə əlaqəsini admin interfeysidə inline göstərmək üçün:

```python
from .models import Choice

class ChoiceInline(admin.TabularInline):
    model = Choice
    extra = 3

class QuestionAdmin(admin.ModelAdmin):
    inlines = [ChoiceInline]

admin.site.register(Question, QuestionAdmin)
```

`TabularInline` və `StackedInline` stil variantları mövcuddur. `extra` — yeni blank choice formalarının sayı.

## 4. Admin başlıqlarını dəyişmək
Admin saytının başlığı və adı aşağıdakı kimi dəyişdirilə bilər:

```python
admin.site.site_header = "My Project Admin"
admin.site.site_title = "Admin Panel"
admin.site.index_title = "Xoş gəldiniz"
```

Bu sətirləri `admin.py`-yə və ya layihə `urls.py`-sinə əlavə edə bilərsiniz.

## 5. Form sahələrinin qruplaşdırılması (`fieldsets`)
Form görünüşündə sahələri qruplaşdırmaq üçün `fieldsets` istifadə olunur:

```python
class QuestionAdmin(admin.ModelAdmin):
    fieldsets = [
        (None,               {'fields': ['question_text']}),
        ('Date information', {'fields': ['pub_date']}),
    ]
```

`fieldsets` başlıqlı və başlıqsız bölmələr yaradır.

## 6. Custom admin formaları və actions
- `actions` ilə admin siyahısından xüsusi əməliyyatlar icra etmək olar.
- Model üçün öz Form sinifinizi təyin edib `form = YourForm` qoymaq mümkündür.

```python
def make_published(modeladmin, request, queryset):
    queryset.update(pub_date=timezone.now())
make_published.short_description = "Mark selected questions as published"

class QuestionAdmin(admin.ModelAdmin):
    actions = [make_published]
```

## 7. İcazələr və görünüşə nəzarət
`ModelAdmin`-də `readonly_fields`, `exclude`, `save_model` kimi metodlar və atributlarla daha incə nəzarət mümkündür.

## 8. Tam misal
`polls/admin.py` nümunə faylı:

```python
from django.contrib import admin
from .models import Question, Choice
from django.utils import timezone

class ChoiceInline(admin.TabularInline):
    model = Choice
    extra = 3

def make_published(modeladmin, request, queryset):
    queryset.update(pub_date=timezone.now())
make_published.short_description = "Mark selected questions as published"

class QuestionAdmin(admin.ModelAdmin):
    list_display = ('question_text', 'pub_date', 'was_published_recently')
    list_filter = ('pub_date',)
    search_fields = ('question_text',)
    inlines = [ChoiceInline]
    actions = [make_published]
    fieldsets = [
        (None, {'fields': ['question_text']}),
        ('Date information', {'fields': ['pub_date']}),
    ]

admin.site.register(Question, QuestionAdmin)
admin.site.register(Choice)

# Customize admin site titles
admin.site.site_header = "Polls administration"
admin.site.site_title = "Polls Admin"
admin.site.index_title = "Welcome to Polls admin"
```

---

Bu `.md` faylları GitHub-a yükləmək üçün hazırdır. Mən artıq bunları `/mnt/data`-da yaratdım.
