
Components are organized as follows:
```
  Root
    App
      (main component goes here)
```


The following routes will compose the main component:
### `/`
  * `index`
      - `NavBar`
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
  - `NavBar`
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
  - `NavBar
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
  ` `NavBar`
  - `Watch

### `/messages`
  - `NavBar`
  - `MessagesComponent`
    - `MessageListComponent`
      - `MessageListItemComponent`
    - `MessageComponent`
      - `MessageHeaderComponent`
      - `MessageBodyComponent` 

