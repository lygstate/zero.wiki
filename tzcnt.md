```c
/* Allow using the tzcnt intrinsics even for non-BMI targets. Since the TZCNT
   instruction behaves as BSF on non-BMI targets, there is code that expects
   to use it as a potentially faster version of BSF. */
#pragma GCC push_options
#pragma GCC target("bmi")

extern __inline unsigned short __attribute__((__gnu_inline__, __artificial__))
__tzcnt_u16 (unsigned short __X)
{
  return __builtin_ia32_tzcnt_u16 (__X);
}

extern __inline unsigned short __attribute__((__gnu_inline__, __artificial__))
_tzcnt_u16 (unsigned short __X)
{
  return __builtin_ia32_tzcnt_u16 (__X);
}

extern __inline unsigned int __attribute__((__gnu_inline__, __artificial__))
__tzcnt_u32 (unsigned int __X)
{
  return __builtin_ia32_tzcnt_u32 (__X);
}

extern __inline unsigned int __attribute__((__gnu_inline__, __artificial__))
_tzcnt_u32 (unsigned int __X)
{
  return __builtin_ia32_tzcnt_u32 (__X);
}

extern __inline int __attribute__((__gnu_inline__, __artificial__))
_mm_tzcnt_32 (unsigned int __X)
{
  return (int)__builtin_ia32_tzcnt_u32 (__X);
}

#ifdef  __x86_64__

extern __inline unsigned long long __attribute__((__gnu_inline__, __artificial__))
__tzcnt_u64 (unsigned long long __X)
{
  return __builtin_ia32_tzcnt_u64 (__X);
}

extern __inline unsigned long long __attribute__((__gnu_inline__, __artificial__))
_tzcnt_u64 (unsigned long long __X)
{
  return __builtin_ia32_tzcnt_u64 (__X);
}

extern __inline long long __attribute__((__gnu_inline__, __artificial__))
_mm_tzcnt_64 (unsigned long long __X)
{
  return (long long)__builtin_ia32_tzcnt_u64 (__X);
}

#endif /* __x86_64__  */

#pragma GCC pop_options

int main () {
   int y = 138;
   int x = _mm_tzcnt_32(y);
   return 0;
}

```