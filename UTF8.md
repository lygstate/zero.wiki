```c
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <locale.h>
#include <windows.h>
#include <winternl.h>
// cl /MD /utf-8 utf8.c /link /SUBSYSTEM:CONSOLE,5.01
int main()
{
   _locale_t locale_utf8 = _create_locale(LC_ALL, ".65001");
   _locale_t locale_default = _create_locale(LC_ALL, "");
   printf("locale_utf8:%p locale_default:%p\n", locale_utf8, locale_default);
   char buf[128];
   int i;
   wchar_t ws[] = L"中";
   printf("ws _countof:%d\n", (int)_countof(ws));
   UNICODE_STRING str;
   str.Length = sizeof(ws) - 2;
   str.MaximumLength = sizeof(ws);
   str.Buffer = ws;
   for (i = 0; i < _countof(ws); ++i) {
      printf("%04x", ws[i]);
   }
   _printf_l("\nws:\n[%wZ]\n",locale_default, &str);
   printf("\nws:\n[%wZ]\n",&str);
   int count = _snprintf_l(buf, sizeof(buf), "%wZ", locale_utf8, &str);
   printf("count:%d strlen:%d\n", count, (int)strlen(buf));
   for (i = 0; i < count; ++i) {
      printf("%02x", (unsigned char)(buf[i]));
   }
   return 0;
}


```