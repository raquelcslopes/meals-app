# Meals App

Uma aplicação Flutter para explorar receitas, filtrar refeições por preferências alimentares e marcar favoritas.

## Funcionalidades

- Listagem de categorias de refeições
- Visualização de detalhes de cada refeição (ingredientes e passos)
- Filtros por tipo de dieta: sem glúten, sem lactose, vegetariana, vegan
- Marcação/desmarcação de refeições favoritas

## Tecnologias

- [Flutter](https://flutter.dev/)
- [Riverpod](https://riverpod.dev/) para gestão de estado
- [Google Fonts](https://pub.dev/packages/google_fonts)

## Estrutura de Pastas

- `lib/screens/` — Ecrãs principais da app
- `lib/providers/` — Providers Riverpod para filtros, favoritos e refeições
- `lib/models/` — Modelos de dados
- `lib/widgets/` — Componentes reutilizáveis

## Como correr

1. Instala o [Flutter](https://docs.flutter.dev/get-started/install)
2. Corre `flutter pub get` para instalar dependências
3. Corre a app com `flutter run`

## Personalização

- Adiciona ou edita refeições em `lib/data/dummy_data.dart`
- Modifica temas em `lib/main.dart`

## Licença

Projeto para fins educativos.
