# Site portfólio do Home In Work

Página de apresentação do aplicativo Home In Work: telas do app, passo a passo do pedido,
onde o serviço acontece, pagamento protegido, parte do profissional, perfil, guia do app, segurança,
dúvidas frequentes, bastidores técnicos e o vídeo.

É um site estático (HTML e CSS, sem build): abra o `index.html` no navegador ou
publique a pasta inteira em qualquer hospedagem de site estático.

- `index.html`: a página inteira (estilo e um script pequeno: carrossel de passos, faixa de categorias,
  calculadora de quanto o profissional recebe e animações ao rolar, que respeitam "reduzir movimento")
- `img/`: telas ilustrativas do app (com dados de exemplo), ícone e capa do vídeo
- `video.mp4`: o vídeo que explica como o app funciona (85 segundos)

Para ver no computador com um servidor local:

```powershell
python -m http.server 8090
```

e abra http://127.0.0.1:8090
