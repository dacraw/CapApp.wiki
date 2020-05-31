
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
  - `SessionFormComponent`
  - `DisclaimerComponent`
  - `SidebarFeaturesComponent`
### `/login`
  - `ImageComponent`
  - `SessionFormComponent`
note: although both `/signup` and `/login` will have different components, they will utilize the same form components for demo'ing simplicity.

### `/dashboard`
  - `DashboardComponent`
  - `PerformanceComponent`
  - `SidebarComponent`
    - `OwnedStocksIndexComponent`
      - `OwnedStocksIndexHeaderComponent`
      - `OwnedStocksIndexItemComponent`
    - `WatchlistsIndexComponent`
      - `WatchlistsHeaderComponent`
        - `WatchlistFormComponent`
      - `WatchlistsIndexItemComponent`
  - `NotificationsComponent`
    - `NotificationsItemComponent`
  - `NewsComponent`
    - `NewsItemComponent`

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

### `/watchlist/:id`
  - `Watch

### `/messages`
  - `MessagesComponent`
    - `MessageListComponent`
      - `MessageListItemComponent`
    - `MessageComponent`
      - `MessageHeaderComponent`
      - `MessageBodyComponent` 

