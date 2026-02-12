# LombardChain
LombardChain


Frontend: React/TS + NEAR Wallet Selector
Backend: Shade Protocol (приватность) + NEAR AI Private Cloud
AI: Shade Agent для оценки залогов (Midjourney-like для фото)
Intents: NEAR Intents для matching
Storage: NEAR Global Contracts (user-owned data)
DB: IPFS + ваш VCF как seed-контакты [file:77]

1. Загрузка VCF → Shade Agent парсит контакты приватно
2. Клиент: фото часов → AI-оценка 15 000₽
3. Intent: "Найди ломбард с ставкой >12% под залог 15k"
4. Матчинг: 3 ломбарда → chain sig → смарт-контракт займа
5. Дашборд: ROI, дефолты, реал-тайм intents
