# Usage Guide for ScrollToTop Component

````md
import { ScrollToTop } from '..path-to-your-component';

<ScrollToTop />

```function App() {
  return (
    <div className="flex min-h-screen flex-col">
      <ToastContainer />
      <Header />
      <ScrollToTop />
      <main className="flex-1">
        <Outlet />
      </main>
      <Footer />
    </div>
  );
} export default App;
```
````

## Description

The `ScrollToTop` component is designed to enhance user experience by providing a quick way to scroll back to the top of the page. It typically appears when the user scrolls down a certain distance and disappears when they are near the top of the page.

## Props

The `ScrollToTop` component does not require any props. It is self-contained and manages
its own visibility and functionality.

## Example Usage

To use the `ScrollToTop` component, simply import it and include it in your main
application layout, as shown in the example above. The component will automatically handle its visibility based on the user's scroll position.
