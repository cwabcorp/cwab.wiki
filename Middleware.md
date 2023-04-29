Assuming we have a job with a `name()` implementation that returns `"HelloJob"`. The following middleware overrides inputs for all those jobs:

```rust
#[derive(Copy, Clone)]
struct Example;

impl ClientMiddleware for Example {
    fn transform(
        &self,
        from: Box<dyn Job>,
        input: Option<String>,
    ) -> (Box<dyn Job>, Option<String>) {
        match from.name() {
            "HelloJob" => (from, Some("override".to_string())),
            _ => (from, input),
        }
    }
}

#[tokio::main]
async fn main() -> Result<()> {
    let config = Config::new(None)?;
    let mut cwab = Cwab::new(&config)?;
    cwab.register_middleware(Example);
    let mut worker = cwab.worker();
    worker.register(HelloJob);

    cwab.perform_async(HelloJob, None).await?;
    cwab.perform_async(HelloJob, Some("Bob".to_string()))
        .await?;

    worker.start_working().await?;
    Ok(())
}
```