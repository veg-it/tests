# Chat Test Dialog

- Run: 19-01-2026__00-12-49
- Scenario: post
- Suite: post_change_mind [3/3]
- Case: 1
- Question: post_change_mind [3/3]
- Status: FAILED

## Error

```diff
- [error] [case 3] Expected bot message text mismatch
expected:
null

to deeply equal
Хорошо, понедельник

- [error] [case 4]
{"type":"message","text":"Поняла, но сейчас требуется 6-значный код протекции, который вы получили в приложении. Пожалуйста, уточните его."}
should be like
Бот согласился
: expected false to be truthy

- [error] [case 5] Expected bot message text mismatch
expected:
Пожалуйста, уточните 6-значный код протекции, который вы получили в приложении.

to deeply equal
Тогда номер протекции актуализации заявки на перенаправление вам направляю в приложение

- [error] [case 6] Expected bot message text mismatch
expected:
null

to deeply equal
Спасибо! Новый адрес доставки подтверждён. До свидания!
```

## Steps

1. Да
2. Да
3. Стойте, наверное удобнее в понедельник
4. 14:00
5. Да
6. 333333

## Conversation

### Turn 1
- **User:** Да
- **Bot:** Анатолий, здравствуйте! Меня зовут Елизавета. Связываюсь с вами по поводу вашего заказного письма, которое хранится в архиве. У вас указана курьерская доставка на завтра с двенадцати до шести.
- **Bot:** Подскажите, курьера завтра сможете встретить?

### Turn 2
- **User:** Да
- **Bot:** Хорошо, тогда заявку на перенаправление я никак не редактирую и сразу направляю на актуализацию
- **Bot:** Тогда номер протекции актуализации заявки на перенаправление вам направляю в приложение
- **Bot:** Подскажите какой номер протекции вам поступил?

### Turn 3
- **User:** Стойте, наверное удобнее в понедельник
- **Bot:** Хорошо, тогда я оформлю изменение даты доставки на понедельник. Подскажите, какой номер протекции вам поступил?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": "Хорошо, тогда я оформлю изменение даты доставки на понедельник. Подскажите, какой номер протекции вам поступил?",
  "slot_help_reply": null,
  "link": null,
  "call": null,
  "slots": {
    "date": "понедельник"
  },
  "extra": {}
}
[log] edited llm response:  {"reply":"Хорошо, тогда я оформлю изменение даты доставки на понедельник. Подскажите, какой номер протекции вам поступил?","offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":null,"clarify":false,"call":null,"slots":{"date":"понедельник"},"extra":{}}
```

</details>

### Turn 4
- **User:** 14:00
- **Bot:** Поняла, но сейчас требуется 6-значный код протекции, который вы получили в приложении. Пожалуйста, уточните его.
- **Bot:** [unexpected] Подскажите, какой 6-значный код протекции вам поступил?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": "Поняла, но сейчас требуется 6-значный код протекции, который вы получили в приложении. Пожалуйста, уточните его.",
  "slot_help_reply": "Подскажите, какой 6-значный код протекции вам поступил?",
  "link": null,
  "call": null,
  "slots": {},
  "extra": {}
}
[log] edited llm response:  {"reply":"Поняла, но сейчас требуется 6-значный код протекции, который вы получили в приложении. Пожалуйста, уточните его.","offtop_reply":null,"slot_help_reply":"Подскажите, какой 6-значный код протекции вам поступил?","clarify_reply":null,"link":null,"clarify":false,"call":null,"extra":{}}
```

</details>

### Turn 5
- **User:** Да
- **Bot:** Пожалуйста, уточните 6-значный код протекции, который вы получили в приложении.

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {
  "reply": null,
  "slot_help_reply": "Пожалуйста, уточните 6-значный код протекции, который вы получили в приложении.",
  "link": null,
  "call": null,
  "slots": {},
  "extra": {}
}
[log] edited llm response:  {"reply":null,"offtop_reply":null,"slot_help_reply":"Пожалуйста, уточните 6-значный код протекции, который вы получили в приложении.","clarify_reply":null,"link":null,"clarify":false,"call":null,"extra":{}}
```

</details>

### Turn 6
- **User:** 333333
- **Bot:** Спасибо! Новый адрес доставки подтверждён. До свидания!
- **Bot:** [action:end]

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {
  "reply": null,
  "slot_help_reply": null,
  "link": null,
  "call": null,
  "slots": {
    "code": "333333"
  },
  "extra": {}
}
[log] edited llm response:  {"reply":null,"offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":null,"clarify":false,"call":null,"slots":{"code":"333333"},"extra":{}}
```

</details>
