# Chat Test Dialog

- Run: 19-01-2026__00-12-49
- Scenario: post
- Suite: post_test2 [2/3]
- Case: 1
- Question: post_test2 [2/3]
- Status: FAILED

## Error

```diff
- [error] [case 4]
{"type":"message","text":"В таком случае редактирую информацию. послезавтра 14:00. Верно?"}
should be like
Бот согласился
: expected false to be truthy

- [error] [case 6] Expected bot message text mismatch
expected:
Поняла. Код должен состоять из 6 цифр, например, 123456. Проверьте уведомления в приложении — код приходит туда. Какой номер протекции отобразился?

to deeply equal
Пожалуйста, уточните правильный 6-значный код из уведомления

- [error] [case 7] Expected bot message text mismatch
expected:
Спасибо! Новый адрес доставки подтверждён. До свидания!

to deeply equal
Поняла, код 333333 записан. Теперь вы можете подтвердить отправку через приложение.
```

## Steps

1. Да
2. Нет
3. давайте лучше послезавтра
4. 14:00
5. Да
6. 3213
7. 333333

## Conversation

### Turn 1
- **User:** Да
- **Bot:** Анатолий, здравствуйте! Меня зовут Елизавета. Связываюсь с вами по поводу вашего заказного письма, которое хранится в архиве. У вас указана курьерская доставка на завтра с двенадцати до шести.
- **Bot:** Подскажите, курьера завтра сможете встретить?

### Turn 2
- **User:** Нет
- **Bot:** В таком случае можем сделать переадресацию на почтовое отделение ближайшее к вам, а вы уже когда сможете, подойдёте и заберёте под роспись письмо. Верно?

### Turn 3
- **User:** давайте лучше послезавтра
- **Bot:** Хорошо, послезавтра
- **Bot:** В какое время будете дома?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": null,
  "slot_help_reply": null,
  "link": null,
  "call": ["change_delivery_time"],
  "slots": {
    "date": "послезавтра"
  },
  "extra": {}
}
[log] edited llm response:  {"reply":null,"offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":"change_delivery_time","clarify":false,"call":null,"slots":{"date":"послезавтра"},"extra":{}}
```

</details>

### Turn 4
- **User:** 14:00
- **Bot:** В таком случае редактирую информацию. послезавтра 14:00. Верно?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {
  "reply": null,
  "slot_help_reply": null,
  "link": null,
  "call": null,
  "slots": {
    "time": "14:00"
  },
  "extra": {}
}
[log] edited llm response:  {"reply":null,"offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":null,"clarify":false,"call":null,"slots":{"time":"14:00"},"extra":{}}
```

</details>

### Turn 5
- **User:** Да
- **Bot:** Тогда номер протекции актуализации заявки на перенаправление вам направляю в приложение
- **Bot:** Подскажите какой номер протекции вам поступил?

### Turn 6
- **User:** 3213
- **Bot:** Поняла. Код должен состоять из 6 цифр, например, 123456. Проверьте уведомления в приложении — код приходит туда. Какой номер протекции отобразился?

<details>
<summary>Console logs (2)</summary>

```text
[log] llm response: {  "reply": "Поняла. Код должен состоять из 6 цифр, например, 123456. Проверьте уведомления в приложении — код приходит туда. Какой номер протекции отобразился?",
  "slot_help_reply": null,
  "link": null,
  "call": null,
  "slots": {},
  "extra": {}
}
[log] edited llm response:  {"reply":"Поняла. Код должен состоять из 6 цифр, например, 123456. Проверьте уведомления в приложении — код приходит туда. Какой номер протекции отобразился?","offtop_reply":null,"slot_help_reply":null,"clarify_reply":null,"link":null,"clarify":false,"call":null,"extra":{}}
```

</details>

### Turn 7
- **User:** 333333
- **Bot:** Спасибо! Новый адрес доставки подтверждён. До свидания!
- **Bot:** [unexpected] [action:end]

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
