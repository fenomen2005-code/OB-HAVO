# OB-havo bot
---
##Botning vazifalari 
-1 Istalgan davlat shaharlarini ob-havosini chiqarib bera oladi
-2 OB-havo ma'lumotlarini tahlilaydi va sizga kerakli ma'lumotlarni beradi
-3 Shahar kiritsangiz avtomatik saqlash imkoniyatlari mavjud
---


### Ishga tushirish jarayoni quidagicha
-1 Loihani yukla olasiz
-2 script.sql ma'lumotlar baz'asini yaratib olasiz
-3 Noutbugingizga vertual muhit yaratasiz  
'''bash
# windovs
python -m venv .venv

# macOS / Linux
python3 -m venv .venv

'''
---
#Virtual muhitni aktivlashtirish
'''bash
# windovs
.venv\Scripts\Activate
---
# macOS / 

source .venv/bin/activate
'''
# virtual muhitdagi kutubxonalarni aktivlashtirish
'''bash
pip install -r requirements.txt
'''
---

# .env faylni hosil qilish
'''
WEATHER_TOKEN=
BOT_TOKEN=
ADMINS=
DB_NAME=
DB_USER=
DB_PASSWORD=
DB_HOST=localhost
DB_PORT=

'''
---
# Botni ishga tushirish 
'''bash
python main.py
'''
