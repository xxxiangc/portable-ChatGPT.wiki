Welcome to the portable-ChatGPT wiki!

# `````**Development board: AMB82 MINI**`````

 ![](https://private-user-images.githubusercontent.com/163724037/316318223-452920f3-c3ad-4939-8632-abc3293fd4a0.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE2MTIzNTIsIm5iZiI6MTcxMTYxMjA1MiwicGF0aCI6Ii8xNjM3MjQwMzcvMzE2MzE4MjIzLTQ1MjkyMGYzLWMzYWQtNDkzOS04NjMyLWFiYzMyOTNmZDRhMC5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyOFQwNzQ3MzJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0zZWUxNzdlOGNmOTQ3ODg5Yjc5MjAxNjdlM2JlMWU1ZGE1OTI2MjMwMjQwMjIzZmJhMDc1YzQ5MTg5ZWEzOTU2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.68g--ksLhO8vP8QSsydM8Da0tdvIjHQSry96l9OchAo)

RTL8735B: https://www.amebaiot.com/en/amebapro2/ 32-bit Arm v8M, up to 500MHz, 768KB ROM, 512KB RAM, 16MB Flash (MCM embedded DDR2/DDR3L up to 128MB) 802.11 a/b/g/n WiFi 2.4GHz/5GHz, BLE 5.1, NN Engine 0.4 TOPS, Crypto Engine, Audo Codec, … RTL8735B: 32-bit Arm v8M, up to 500MHz, 768KB ROM, 512KB RAM, 16MB Flash (MCM embedded DDR2/DDR3L up to 128MB) 802.11 a/b/g/n WiFi 2.4GHz/5GHz, BLE 5.1, NN Engine 0.4 TOPS, Crypto Engine, Audo Codec, …

Ameba Arduino：https://www.amebaiot.com/en/ameba-arduino-summary/

Amebapro2 AMB82-mini Arduino Example Guides：https://www.amebaiot.com/en/amebapro2-amb82-mini-arduino-peripherals-examples/

Amebapro2 AMB82-mini Arduino getting started：https://www.amebaiot.com/en/amebapro2-amb82-mini-arduino-getting-started/

***


## `````**portable‐ChatGPT project report [# [AI自駕玩具車] 利用DQN讓玩具車學習自動避開路障**`````

https://private-user-images.githubusercontent.com/163724037/313536511-eac602c4-822a-441e-b018-8a3eeebc0ab9.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE2MTI2NDUsIm5iZiI6MTcxMTYxMjM0NSwicGF0aCI6Ii8xNjM3MjQwMzcvMzEzNTM2NTExLWVhYzYwMmM0LTgyMmEtNDQxZS1iMDE4LThhM2VlZWJjMGFiOS5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyOFQwNzUyMjVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kZTQxNzVkNzJhYzY4MWUyMmIxNmY1NWYzODM3ZjM1ODExOWI1NDhiZTQxODMxZDI0OWFhYzQwZTQ5OWQ0NWQ1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.MzTq4nKN14Ozyn94sjlHjAI-WFwwEXZLK10HWIZRFHU

**Product Definition (Portable EdgeAI Device)**

1.Audio/Speech Recongition
2.Text to LLM
3.Receive Generated-Text
(to Display Text on TFT-LCD)
4.Text-to-Speech engine to generate .wav/.mp3
5.Play .wav/mp3 to Speaker

利用RL-DQN 強化學習自動駕駛
DQN Image
https://private-user-images.githubusercontent.com/163724037/313537031-a73c9984-7f16-4b20-bb9d-d015a4224a51.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTE2MTI2NDUsIm5iZiI6MTcxMTYxMjM0NSwicGF0aCI6Ii8xNjM3MjQwMzcvMzEzNTM3MDMxLWE3M2M5OTg0LTdmMTYtNGIyMC1iYjlkLWQwMTVhNDIyNGE1MS5qcGc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjQwMzI4JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI0MDMyOFQwNzUyMjVaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xZmZhOTI4NGFkNTUwYzZhNWNmMzY0NDk2ZmEyYThjNmM1OWFlZjkyYmI5Y2RjMTQ2MWM5OWI2OGM2MDNiYjdhJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZhY3Rvcl9pZD0wJmtleV9pZD0wJnJlcG9faWQ9MCJ9.hyaOFSfnjiF7AXtQcAv-y9OhklfWNeF9jiB8a3pgWLo

Project Milestones
1.Choose Development Board
2.List Key Features
3.Draw Functional Block Diagrams
4.EVB & Tool exercise
5.Key Features proof-of-concept
6.Main Hardware Design
7.Key Software Design
8.Functional Verification
9.System Integration & Testing
10.Project Report & Summary

***


### ******Product features******

1.可以辨識眼前是否出現障礙物
2.可以辨識障礙物是甚麼物體
3.當辨識到眼前出現障礙物的時候可以自動避開 障礙物
4.可以遠端遙控玩具車來避開障礙物
5.可以自動按照地上規劃的路徑來行駛