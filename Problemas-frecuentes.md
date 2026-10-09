Soluciones a los errores más habituales al usar rFirma. Si el tuyo no aparece, [abre un issue](https://github.com/sgomez/rfirma/issues/new) con el código de error (`SAF_NN`) y el texto que lo acompaña.

## Windows

### `SAF_45` con «os error 10013» al firmar desde una sede

El mensaje se parece a este:

```
SAF_45: 63117: An attempt was made to access a socket in a way forbidden by its access permissions. (os error 10013)
```

**Qué pasa.** La sede electrónica pide a rFirma que escuche en un puerto local (normalmente el `63117`) para devolverle la firma, y Windows le niega ese puerto. No es que esté ocupado (ese error sería el 10048): Windows lo tiene vetado. El AutoFirma original falla igual en este caso, porque usa el mismo puerto.

**Causas, de más a menos probable:**

1. **Hyper-V, WSL2 o Docker Desktop han reservado el puerto.** Al arrancar, el servicio WinNAT reserva bloques de puertos del rango dinámico (49152–65535), y el `63117` cae dentro.
2. **El AutoFirma original está abierto en segundo plano** y tiene el puerto en uso exclusivo. Java lo abre así en Windows, y entonces otro programa recibe el error 10013 en lugar del 10048.
3. **Un antivirus o una política de seguridad corporativa** bloquea el puerto.

**Cómo comprobarlo y resolverlo.**

1. Abre una consola (`cmd`) y mira si el puerto está en un rango reservado:

   ```
   netsh interface ipv4 show excludedportrange protocol=tcp
   ```

   Si algún rango incluye el `63117`, es la causa 1. En una consola **como administrador**, reinicia WinNAT para que libere las reservas:

   ```
   net stop winnat
   net start winnat
   ```

   Vuelve a firmar. Las reservas pueden cambiar en el siguiente reinicio del equipo; si el problema vuelve, repite estos pasos.

2. Si el puerto no aparece en ningún rango reservado, busca qué proceso lo usa:

   ```
   netstat -ano | findstr :63117
   tasklist /fi "pid eq <PID>"
   ```

   Sustituye `<PID>` por el número de la última columna de `netstat`. Si es `java.exe` o `javaw.exe`, probablemente se trata del AutoFirma original: ciérralo (también desde el icono de la bandeja del sistema) y vuelve a firmar.

3. Si nada de lo anterior aparece, revisa el antivirus o consulta al servicio informático de tu organización.
