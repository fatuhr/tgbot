import asyncio
import logging
from aiogram import Bot, Dispatcher, F
from aiogram.types import (
    Message, CallbackQuery, InlineKeyboardMarkup,
    InlineKeyboardButton, ReplyKeyboardMarkup, KeyboardButton
)
from aiogram.filters import CommandStart, Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.enums import ParseMode
from aiogram.client.session.aiohttp import AiohttpSession
from deep_translator import GoogleTranslator

# ─── CONFIG ───────────────────────────────────────────────────────────────────
BOT_TOKEN = "8254627450:AAGeqkU_-La_69yDg_jPzFVcw-BQXuMETbg"

# Прокси для v2ray/Xray — укажи свой порт:
# v2rayN  → обычно 10809
# Nekoray → обычно 2080
# Clash   → обычно 7890
# Hiddify → обычно 2334
# Если VPN работает системно и прокси не нужен — поставь PROXY = None
PROXY = "socks5://127.0.0.1:10808"

# ─── INIT ─────────────────────────────────────────────────────────────────────
logging.basicConfig(level=logging.INFO)
session = AiohttpSession(proxy=PROXY) if PROXY else AiohttpSession()
bot = Bot(token=BOT_TOKEN, session=session)
dp = Dispatcher(storage=MemoryStorage())

# ─── LANGUAGES ────────────────────────────────────────────────────────────────
LANGUAGES = {
    "🇬🇧 Английский":    "en",
    "🇦🇲 Армянский":     "hy",
    "🇩🇪 Немецкий":      "de",
    "🇫🇷 Французский":   "fr",
    "🇪🇸 Испанский":     "es",
    "🇮🇹 Итальянский":   "it",
    "🇯🇵 Японский":      "ja",
    "🇨🇳 Китайский":     "zh-CN",
    "🇸🇦 Арабский":      "ar",
    "🇹🇷 Турецкий":      "tr",
    "🇰🇷 Корейский":     "ko",
    "🇵🇹 Португальский": "pt",
    "🇵🇱 Польский":      "pl",
    "🇺🇦 Украинский":    "uk",
}

LANG_PREFIX = "lang_"

# ─── STATES ───────────────────────────────────────────────────────────────────
class TranslateStates(StatesGroup):
    waiting_for_text = State()

# ─── KEYBOARDS ────────────────────────────────────────────────────────────────
def get_main_keyboard() -> ReplyKeyboardMarkup:
    return ReplyKeyboardMarkup(
        keyboard=[
            [
                KeyboardButton(text="Перевести", icon_custom_emoji_id="5870753782874246579"),
            ],
            [
                KeyboardButton(text="Помощь", icon_custom_emoji_id="6028435952299413210"),
                KeyboardButton(text="О боте", icon_custom_emoji_id="6030400221232501136"),
            ],
        ],
        resize_keyboard=True,
    )

def get_languages_keyboard() -> InlineKeyboardMarkup:
    buttons = []
    items = list(LANGUAGES.items())
    for i in range(0, len(items), 2):
        row = []
        for name, code in items[i:i + 2]:
            row.append(InlineKeyboardButton(
                text=name,
                callback_data=f"{LANG_PREFIX}{code}",
            ))
        buttons.append(row)
    buttons.append([
        InlineKeyboardButton(
            text="Отмена",
            callback_data="cancel",
            icon_custom_emoji_id="5870657884844462243",
        )
    ])
    return InlineKeyboardMarkup(inline_keyboard=buttons)

def get_result_keyboard() -> InlineKeyboardMarkup:
    return InlineKeyboardMarkup(inline_keyboard=[
        [
            InlineKeyboardButton(
                text="Перевести ещё раз",
                callback_data="translate_again",
                icon_custom_emoji_id="5345906554510012647",
            ),
        ],
        [
            InlineKeyboardButton(
                text="Выбрать другой язык",
                callback_data="choose_language",
                icon_custom_emoji_id="5870801517140775623",
            ),
        ],
    ])

# ─── HELPERS ──────────────────────────────────────────────────────────────────
def translate_text(text: str, target_lang: str) -> str:
    translator = GoogleTranslator(source="auto", target=target_lang)
    return translator.translate(text)

def lang_name_by_code(code: str) -> str:
    for name, c in LANGUAGES.items():
        if c == code:
            return name
    return code

# ─── HANDLERS ─────────────────────────────────────────────────────────────────

@dp.message(CommandStart())
async def cmd_start(message: Message, state: FSMContext):
    await state.clear()
    await message.answer(
        '<b><tg-emoji emoji-id="6041731551845159060">🎉</tg-emoji> Привет! Я бот-переводчик.</b>\n\n'
        '<tg-emoji emoji-id="5870753782874246579">✍</tg-emoji> Нажми <b>«Перевести»</b>, введи текст и выбери язык.\n\n'
        '<tg-emoji emoji-id="5870764288364252592">🙂</tg-emoji> Поддерживаю 14 языков: английский, армянский, немецкий, французский, испанский и другие.',
        parse_mode=ParseMode.HTML,
        reply_markup=get_main_keyboard(),
    )

@dp.message(Command("help"))
@dp.message(F.text == "Помощь")
async def cmd_help(message: Message):
    await message.answer(
        '<b><tg-emoji emoji-id="6028435952299413210">ℹ</tg-emoji> Как пользоваться ботом?</b>\n\n'
        '<tg-emoji emoji-id="5870994129244131212">👤</tg-emoji> 1. Нажми кнопку <b>«Перевести»</b>\n'
        '<tg-emoji emoji-id="5870753782874246579">✍</tg-emoji> 2. Введи текст, который хочешь перевести\n'
        '<tg-emoji emoji-id="5870801517140775623">🔗</tg-emoji> 3. Выбери язык из списка\n'
        '<tg-emoji emoji-id="5870633910337015697">✅</tg-emoji> 4. Получи перевод!\n\n'
        '<b>Поддерживаемые языки:</b>\n' +
        "\n".join(f"  {name}" for name in LANGUAGES.keys()),
        parse_mode=ParseMode.HTML,
        reply_markup=get_main_keyboard(),
    )

@dp.message(F.text == "О боте")
async def cmd_about(message: Message):
    await message.answer(
        '<b><tg-emoji emoji-id="6030400221232501136">🤖</tg-emoji> О боте</b>\n\n'
        '<tg-emoji emoji-id="6028435952299413210">ℹ</tg-emoji> Использую <b>Google Translate</b> для автоматического перевода.\n\n'
        '<tg-emoji emoji-id="5870930636742595124">📊</tg-emoji> <b>14 языков:</b> английский, армянский, немецкий, французский, испанский, итальянский, японский, китайский, арабский, турецкий, корейский, португальский, польский, украинский.',
        parse_mode=ParseMode.HTML,
        reply_markup=get_main_keyboard(),
    )

@dp.message(F.text == "Перевести")
async def btn_translate(message: Message, state: FSMContext):
    await state.set_state(TranslateStates.waiting_for_text)
    await message.answer(
        '<b><tg-emoji emoji-id="5870753782874246579">✍</tg-emoji> Введите текст для перевода:</b>',
        parse_mode=ParseMode.HTML,
        reply_markup=ReplyKeyboardMarkup(
            keyboard=[[KeyboardButton(text="Отмена ❌")]],
            resize_keyboard=True,
        ),
    )

@dp.message(TranslateStates.waiting_for_text, F.text == "Отмена ❌")
async def cancel_text_input(message: Message, state: FSMContext):
    await state.clear()
    await message.answer(
        '<tg-emoji emoji-id="5870657884844462243">❌</tg-emoji> Отменено.',
        parse_mode=ParseMode.HTML,
        reply_markup=get_main_keyboard(),
    )

@dp.message(TranslateStates.waiting_for_text, F.text)
async def receive_text(message: Message, state: FSMContext):
    await state.update_data(text=message.text)
    await state.set_state(None)
    await message.answer(
        '<b><tg-emoji emoji-id="5870801517140775623">🔗</tg-emoji> Выберите язык перевода:</b>',
        parse_mode=ParseMode.HTML,
        reply_markup=get_languages_keyboard(),
    )

@dp.callback_query(F.data == "cancel")
async def cancel_callback(callback: CallbackQuery, state: FSMContext):
    await state.clear()
    await callback.message.edit_text(
        '<tg-emoji emoji-id="5870657884844462243">❌</tg-emoji> Отменено.',
        parse_mode=ParseMode.HTML,
    )
    await callback.message.answer(
        '<tg-emoji emoji-id="5873147866364514353">🏘</tg-emoji> Главное меню:',
        parse_mode=ParseMode.HTML,
        reply_markup=get_main_keyboard(),
    )
    await callback.answer()

@dp.callback_query(F.data == "translate_again")
async def translate_again(callback: CallbackQuery, state: FSMContext):
    data = await state.get_data()
    text = data.get("text")
    if not text:
        await callback.answer("Текст не найден, введите заново.", show_alert=True)
        return
    await callback.message.edit_text(
        '<b><tg-emoji emoji-id="5870801517140775623">🔗</tg-emoji> Выберите язык перевода:</b>',
        parse_mode=ParseMode.HTML,
        reply_markup=get_languages_keyboard(),
    )
    await callback.answer()

@dp.callback_query(F.data == "choose_language")
async def choose_language(callback: CallbackQuery, state: FSMContext):
    await state.clear()
    await callback.message.edit_text(
        '<b><tg-emoji emoji-id="5870753782874246579">✍</tg-emoji> Введите новый текст для перевода:</b>',
        parse_mode=ParseMode.HTML,
    )
    await state.set_state(TranslateStates.waiting_for_text)
    await callback.answer()

@dp.callback_query(F.data.startswith(LANG_PREFIX))
async def language_chosen(callback: CallbackQuery, state: FSMContext):
    lang_code = callback.data.removeprefix(LANG_PREFIX)
    data = await state.get_data()
    text = data.get("text")

    if not text:
        await callback.answer("Текст не найден. Введите его заново.", show_alert=True)
        return

    await callback.message.edit_text(
        '<tg-emoji emoji-id="5345906554510012647">🔄</tg-emoji> Переводим...',
        parse_mode=ParseMode.HTML,
    )

    try:
        translated = translate_text(text, lang_code)
        lang_name = lang_name_by_code(lang_code)

        result_msg = (
            f'<b><tg-emoji emoji-id="5870633910337015697">✅</tg-emoji> Перевод на {lang_name}:</b>\n\n'
            f'<tg-emoji emoji-id="5870994129244131212">👤</tg-emoji> <b>Оригинал:</b>\n{text}\n\n'
            f'<tg-emoji emoji-id="5870801517140775623">🔗</tg-emoji> <b>Перевод:</b>\n{translated}'
        )

        await callback.message.edit_text(
            result_msg,
            parse_mode=ParseMode.HTML,
            reply_markup=get_result_keyboard(),
        )
        await state.update_data(text=text, last_lang=lang_code)

    except Exception as e:
        logging.error(f"Translation error: {e}")
        await callback.message.edit_text(
            '<tg-emoji emoji-id="5870657884844462243">❌</tg-emoji> <b>Ошибка перевода.</b> Попробуйте позже.',
            parse_mode=ParseMode.HTML,
            reply_markup=get_languages_keyboard(),
        )

    await callback.answer()

# ─── ENTRY POINT ──────────────────────────────────────────────────────────────
async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
