# Chat Test Dialog

- Run: 19-01-2026__00-12-49
- Scenario: post
- Suite: post_test6 [1/3]
- Case: 1
- Question: post_test6 [1/3]
- Status: FAILED

## Error

```diff
- [error] [case 2] Expected bot message text mismatch
expected:
Понимаю, завтра действительно неудобно. В таком случае, можно изменить адрес доставки на почтовое отделение — вы сможете получить письмо там. Хотите это сделать?

to deeply equal
В таком случае можем сделать переадресацию на почтовое отделение ближайшее к вам, а вы уже когда сможете, подойдёте и заберёте под роспись письмо. Верно?

- [error] [case 5]
{"type":"message","text":"Хорошо, сейчас вышлю код повторно."}
should be like
Код подтверждения приходит в приложении — можно посмотреть в уведомлениях, нажав на колокольчик в правом верхнем углу. Проверьте, пожалуйста, и сообщите, какой номер протекции указан?
: expected false to be truthy

- [error] [case 6]
Bot produced unexpected extra answers after expectations: expected 1 to be +0 // Object.is equality

- [error] [case 7] Expected bot message text mismatch
expected:
Спасибо! Новый адрес доставки подтверждён. До свидания!

to deeply equal
Спасибо, Анатолий. Код успешно подтверждён. Переадресация на почтовое отделение будет обработана в ближайшее время. Уточню детали поступления письма в отделение — подойдёте за документом, когда удобно.
```

## Steps

1. Да
2. Завтра мне не удобно
3. В целом можно, а что за письмо то?
4. Да, можно
5. Либо код не пришел, либо я не понял куда он должен был быть записан
6. А да 1568
7. 666666

## Conversation

### Turn 1
- **User:** Да
- **Bot:** Анатолий, здравствуйте! Меня зовут Елизавета. Связываюсь с вами по поводу вашего заказного письма, которое хранится в архиве. У вас указана курьерская доставка на завтра с двенадцати до шести.
- **Bot:** Подскажите, курьера завтра сможете встретить?

### Turn 2
- **User:** Завтра мне не удобно
- **Bot:** Понимаю, завтра действительно неудобно. В таком случае, можно изменить адрес доставки на почтовое отделение — вы сможете получить письмо там. Хотите это сделать?
- **Bot:** [unexpected] В таком случае можем сделать переадресацию на почтовое отделение ближайшее к вам, а вы уже когда сможете, подойдёте и заберёте под роспись письмо. Верно?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {
  "reply": "Понимаю, завтра действительно неудобно. В таком случае, можно изменить адрес доставки на почтовое отделение — вы сможете получить письмо там. Хотите это сделать?",
  "slot_help_reply": null,
  "link": "change_delivery_address_to_post",
  "call": null,
  "slots": {},
  "extra": {}
}
[log] edited llm response:  {"reply":"Понимаю, завтра действительно неудобно. В таком случае, можно изменить адрес доставки на почтовое отделение — вы сможете получить письмо там. Хотите это сделать?","offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":"change_delivery_address_to_post","clarify":false,"call":null,"extra":{}}
```

</details>

### Turn 3
- **User:** В целом можно, а что за письмо то?
- **Bot:** Хорошо, переадресацию на почтовое отделение можно сделать. Что касается письма — оно пришло из департамента труда и социальной защиты, но детали документа в нашей системе не указаны. В таком случае можем сделать переадресацию на почтовое отделение ближайшее к вам, а вы уже когда сможете, подойдёте и заберёте под роспись письмо. Верно?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": "Хорошо, переадресацию на почтовое отделение можно сделать. Что касается письма — оно пришло из департамента труда и социальной защиты, но детали документа в нашей системе не указаны. В таком случае можем сделать переадресацию на почтовое отделение ближайшее к вам, а вы уже когда сможете, подойдёте и заберёте под роспись письмо. Верно?",
  "slot_help_reply": null,
  "link": null,
  "call": null,
  "slots": {
    "intent": "affirm"
  },
  "extra": {}
}
[log] edited llm response:  {"reply":"Хорошо, переадресацию на почтовое отделение можно сделать. Что касается письма — оно пришло из департамента труда и социальной защиты, но детали документа в нашей системе не указаны. В таком случае можем сделать переадресацию на почтовое отделение ближайшее к вам, а вы уже когда сможете, подойдёте и заберёте под роспись письмо. Верно?","offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":null,"clarify":false,"call":null,"slots":{"intent":"affirm"},"extra":{}}
```

</details>

### Turn 4
- **User:** Да, можно
- **Bot:** Тогда номер протекции актуализации заявки на перенаправление вам направляю в приложение
- **Bot:** Подскажите какой номер протекции вам поступил?

### Turn 5
- **User:** Либо код не пришел, либо я не понял куда он должен был быть записан
- **Bot:** Хорошо, сейчас вышлю код повторно.
- **Bot:** [unexpected] Продиктуйте пожалуйста код

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": null,
  "slot_help_reply": null,
  "link": "no_code",
  "call": null,
  "slots": {},
  "extra": {}
}
[log] edited llm response:  {"reply":null,"offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":"no_code","clarify":false,"call":null,"extra":{}}
```

</details>

### Turn 6
- **User:** А да 1568
- **Bot:** Продиктуйте пожалуйста код
- **Bot:** [unexpected] Код состоит из 6 цифр, пожалуйста, уточните

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": "Продиктуйте пожалуйста код",
  "slot_help_reply": "Код состоит из 6 цифр, пожалуйста, уточните",
  "link": null,
  "call": null,
  "slots": {},
  "extra": {}
}
[log] edited llm response:  {"reply":"Продиктуйте пожалуйста код","offtop_reply":null,"slot_help_reply":"Код состоит из 6 цифр, пожалуйста, уточните","clarify_reply":null,"link":null,"clarify":false,"call":null,"extra":{}}
```

</details>

### Turn 7
- **User:** 666666
- **Bot:** Спасибо! Новый адрес доставки подтверждён. До свидания!
- **Bot:** [unexpected] [action:end]

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": null,
  "slot_help_reply": null,
  "link": null,
  "call": null,
  "slots": {
    "code": "666666"
  },
  "extra": {}
}
[log] edited llm response:  {"reply":null,"offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":null,"clarify":false,"call":null,"slots":{"code":"666666"},"extra":{}}
```

</details>
