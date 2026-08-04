

Ruzzle-Lego-Mindstorm-Nxc-NodeJS-Solver
==================================

Solucionador de Ruzzle, software y hardware

En el lado del software tenemos:
- script de bash para descargar una captura de pantalla del dispositivo
- imagemagick para procesar la imagen de la captura de pantalla
- tesseract (OCR de código abierto) para el reconocimiento de caracteres
- nodejs para resolver ruzzle y enviar a través de bluetooth a lego mindstorm nxt el plan

En el lado del hardware tenemos:
- Lego Mindstorm (nxt)
- programa Nxc que recibe el plan a través de bluetooth
- Regulador de Posición Absoluta para el control preciso del servomotor

Más información y videos: http://www.albertosarullo.com/blog/lego-plays-ruzzle
