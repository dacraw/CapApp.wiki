
Components are organized as follows:
```
  Root
    App
      NavBar
      (main component goes here)
```


The following routes will compose the main component:
### `/`
  * `index`
      - `MainPromoComponent`
      - `SecondaryPromoComponent`
      - `FractionalSharesComponent`
      - `FeaturesComponent`
      - `ProductsComponent`
      - `FooterComponent`
### `/signup`
  - `LogoComponent`
  - `FormComponent`
  - `DisclaimerComponent`
  - `SidebarFeaturesComponent`
- `/login`
  - `ImageComponent`
  - `FormComponent`
### `/dashboard`
  - `DashboardComponent`
  - `PerformanceComponent`
  - `NotificationsComponent`
    - `NotificationsItemComponent`
  - `NewsComponent`
    - `NewsItemComponent`
  - `WatchlistComponent`
    - `WatchlistHeaderComponent`
    - `WatchlistItemComponent`
### `/stocks/:stockSymbol`
  - `StockShowComponent`
    - `PerformanceComponent`
    - `AboutComponent`
      - `AboutHeaderComponent`
      - `AboutDescriptionComponent`
      - `AboutDetailsComponent`
    - `NewsComponent`
      - `NewsItemComponent`
    - `AnalystComponent`
      - `AnalystRatingComponent`
      - `AnalystMetersComponent`
      - `AnalystCommentsComponent`
        - `AnalystCommentsBullsComponent`
        - `AnalystCommentsBearsComponent`
    - `EarningsComponent`
    - `RelatedStocksComponent`
      - `StockComponent`
  - `TradingWidgetComponent`
    - `TradingWidgetHeaderComponent`
    - `TradingWidgetFormComponent`
    - `TradingWidgetWatchlistToggleComponent`
### `/messages`
  - `MessagesComponent`
    - `MessageListComponent`
      - `MessageListItemComponent`
    - `MessageComponent`
      - `MessageHeaderComponent`
      - `MessageBodyComponent` 

