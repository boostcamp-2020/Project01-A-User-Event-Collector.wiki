```typescript=
const IndexPage: React.FC = () => {
  return (
    <Collector eventConfig={EventObjectExample} dispatch={console.log}>
      <div>
        <Emitter identifier="testClickEvent" eventType={["click"]}>
          <h1>Click Event Tester</h1>
        </Emitter>
        <div>Nothing Div</div>
        <Emitter identifier="testMouseoverEvent" eventType={["mouseover"]}>
          <TestComponent>MouseOver Event Tester</TestComponent>
        </Emitter>
      </div>
    </Collector>
  );
};
```