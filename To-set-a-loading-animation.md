# Loading icon for REST calls

[RESTy app.js file](https://github.com/kevindreyer-CF401JSd/RESTy_3/blob/master/src/App.js)

In js
```JS
handleLoading = stat => {
    this.setState({
      results: `RESTy is waiting for response from REST api: ${this.state.apiurl}`,
      loading: stat,
    })
  }

//Place before a load indicator
this.handleLoading(true)

//Place after load has finished
this.handleLoading(false)

let loadid = this.state.loading ? "loading" : "notloading"

<img src={logo} className="App-logo" id={loadid} alt="logo" />
```

In CSS
```css
.App-logo {
  height: 12vmin;
  pointer-events: none;
  position: absolute;
  right: 50%;
  top: 25%;
  margin-left: auto;
  margin-right: auto;
}

@media (prefers-reduced-motion: no-preference) {
  .App-logo {
    animation: App-logo-spin infinite 20s linear;
  }
}

@keyframes App-logo-spin {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

#loading {
  visibility: visible;
}

#notloading {
  visibility: hidden;
}
```