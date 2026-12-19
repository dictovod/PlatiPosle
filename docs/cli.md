[← Обзор](../README.md) · **Интеграции и CLI**

# Как передать задачу в PlatiPosle

Для Windows x64, начиная с **PlatiPosle 1.0.0**. В 0.7.20 этих команд нет. Закройте старую версию через меню робота. Запустите новую версию вручную и подключите аккаунт.

## Управление мостом в версии 1.1.7

Включайте мост только в доверенном чате. Команды могут выполняться автоматически. Вывод возвращается в чат. Проверяйте выбранную вкладку и отключайте мост по завершении работы.

| Аргумент | Назначение |
|---|---|
| `--bridge-configure ID` | Проверить и сохранить ID расширения и ключ, переданный через stdin в UTF-8. Если мост включён, выключите его перед сменой профиля. |
| `--bridge-status` | Проверить браузер, версию расширения, его ID и метку ключа |
| `--bridge-test [tabId]` | Проверить чтение чата без отправки, получить числовой tabId |
| `--bridge-on [tabId]` | Подключить мост без публикации сообщения |
| `--bridge-attach [tabId]` | Прикрепить PlatiPosle.md без отправки |
| `--bridge-state` | Показать состояние моста в программе |
| `--bridge-off` | Остановить мост. Перед сменой чата дождитесь состояния off. |

Без tabId используется активная вкладка последнего активного окна браузера на выбранном сайте. Параметр tabId обозначает вкладку, ID при настройке обозначает расширение. Прикрепив MD в ChatGPT, напишите и отправьте задачу. Код завершения процесса сам по себе не подтверждает результат действия.

## Ответ в вызывающей программе с версии 1.1.0

Вызов `PlatiPosle.exe --ask-stdin` принимает задание в UTF-8 до EOF. При коде 0 stdout содержит текст ответа в UTF-8 без JSON. Код 7 означает, что итоговый текст недоступен, задача отменена или возникла ошибка. При ненулевом коде проверяйте JSON и чат, не озвучивайте служебный ответ как результат. Ожидание результата после принятия до 15 минут. Тайм-аут не отменяет исполнение. Для подтверждения действий может понадобиться окно помощника. Повторно автоматически задачу не отправляйте.

```python
import subprocess
r = subprocess.run(["PlatiPosle.exe", "--ask-stdin"],
                   input="Который час?".encode(), capture_output=True, timeout=1020)
if r.returncode == 0:
    subprocess.run(["Dictovod.exe", "--speak-stdin", "--voice", "ruslan"],
                   input=r.stdout, check=True)
```

## Первая проверка в PowerShell

~~~powershell
$exe = 'C:\Apps\PlatiPosle\PlatiPosle.exe'
& $exe --version | Out-String
& $exe --send 'Который час?' | Out-String
$LASTEXITCODE
~~~

Укажите свой путь к EXE. Ответ появится в чате. Проверка времени выполняется локально. Для других заданий возможен расход токенов. Сохраняются текущий контекст, выбранная модель и обычные запросы подтверждения. Черновик в поле ввода остаётся на месте.

| Вызов | Действие |
| --- | --- |
| `--send "текст"` | Передаёт один аргумент в текущий чат. Запускает помощника при необходимости. |
| `--stdin` | Принимает UTF-8 из перенаправленного stdin до EOF. Подходит для кавычек, переносов строк и диктовки. |
| `--show` | Открывает окно без отправки задания. |
| `--status` | Проверяет работающий экземпляр без запуска. |
| `--version` или `--help` | Возвращает версию или краткую справку без запуска чата. |

До 16 000 кодовых единиц UTF-16. Пустая строка и NUL запрещены. Пробелы и переводы строк по краям удаляются. Один запуск передаёт одно задание. Запускайте оба приложения от одного пользователя, в одном сеансе Windows с одинаковыми правами.

## Dictovod

**Фиксированная команда.** Пример записи в массиве команд активной группы для сборок Dictovod с действием «Открыть» (`StartProcess`, тип 40). Замените путь к программе. Это фрагмент, сохраняйте остальные команды и настройки каталога.

~~~json
{
  "ID": "pp-local-time-v1",
  "V": ["плати после скажи время"],
  "A": [{"T": 40, "P": ["C:\\Apps\\PlatiPosle\\PlatiPosle.exe", "--send", "\"Который час?\""]}]
}
~~~

Dictovod соединяет параметры после пути пробелами. Внутренние кавычки сохраняют вопрос одним аргументом. В этом режиме передаётся заранее заданный текст.

**Произвольная фраза.** В [руководстве Dictovod 2.8](https://raw.githubusercontent.com/dictovod/Dictovod/refs/heads/main/docs/guide-2.8.html) не описана подстановка диктовки в аргументы запуска. Следующий обработчик нужно подключить в приложении распознавания после получения окончательного текста, до обычной вставки. При фразе «Плати после, составь план встречи» он передаст только «составь план встречи». Промежуточные гипотезы распознавания пропускайте.

### C# (.NET 8, Windows)

~~~csharp
using System;
using System.Diagnostics;
using System.Text;
using System.Threading.Tasks;

public static class PlatiPosleClient
{
    // null оставляет фразу обычному обработчику.
    public static async Task<int?> RouteSpeechAsync(string exe, string recognized)
    {
        const string prefix = "плати после";
        string text = recognized.Trim();
        if (!text.StartsWith(prefix, StringComparison.OrdinalIgnoreCase) ||
            text.Length <= prefix.Length || !" ,:—".Contains(text[prefix.Length]))
            return null;
        string task = text[prefix.Length..].TrimStart(' ', ',', ':', '—');
        if (task.Length == 0 || task.Length > 16000 || task.Contains('\0')) return 2;
        var start = new ProcessStartInfo(exe, "--stdin") {
            UseShellExecute = false, RedirectStandardInput = true,
            StandardInputEncoding = new UTF8Encoding(false),
            RedirectStandardOutput = true
        };
        using var p = Process.Start(start) ?? throw new InvalidOperationException();
        await p.StandardInput.WriteAsync(task);
        p.StandardInput.Close();
        string reply = await p.StandardOutput.ReadToEndAsync();
        await p.WaitForExitAsync();
        Console.WriteLine(reply);
        return p.ExitCode;
    }
}
~~~

### Python 3

~~~python
import json
import subprocess

def send(exe, phrase):
    result = subprocess.run(
        [exe, "--stdin"], input=phrase.encode("utf-8"),
        capture_output=True, timeout=80, shell=False
    )
    return result.returncode, json.loads(result.stdout)
~~~

Передавайте путь из настроек программы. Не собирайте строку для cmd.exe из распознанной речи. Аргументы могут быть видны в списке процессов и журналах запуска. Для диктовки предпочтителен stdin. Фраза попадает в чат и может быть отправлена модели. Любое приложение в том же сеансе с правами пользователя может отправлять задачи.

## Ответ и повторная отправка

PlatiPosle — оконное приложение. Для чтения результата перенаправляйте stdout и дожидайтесь выхода процесса вызова. Кроме успешного --ask-stdin, возвращается одна строка JSON в UTF-8.

~~~json
{"version":"1.0.0","code":0,"status":"accepted"}
~~~

**accepted подтверждает приём задачи.** Итог выполнения смотрите в чате. Для получения итогового текста используйте --ask-stdin.

| Код выхода | status | Что делать |
| --- | --- | --- |
| 0 | accepted, ready, shown, version или текст справки | Вызов успешен. |
| 2 | invalid_input | Проверьте аргументы, длину и кодировку. |
| 3 | unavailable, wrong_owner | Проверьте версию, сеанс, права и запуск приложения. |
| 4 | not_connected | Подключите аккаунт в окне помощника. |
| 5 | busy | Дождитесь ready. Задачи не ставятся в очередь. |
| 6 | unknown | Доставка не подтверждена. Проверьте чат перед повтором. |

При запуске подключение может занять несколько десятков секунд. При тайм-ауте вызывающей программы или обрыве связи не отправляйте фразу повторно автоматически.
