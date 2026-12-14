# dev-cli playground

Conformance fixture for [`antonve/dev-cli`](https://github.com/antonve/dev-cli).

The repository contains three Bazel-owned deployables and the manifests
for the `dev-cli-playground` namespace on the homelab production Talos
cluster under `k8s/dev`. Development previews use Envoy Gateway and require
dev-cli v0.13.0 or newer.

```sh
pnpm install --frozen-lockfile
pnpm typecheck && pnpm build
bazel test --config=agent //...
bazel build --config=agent //apps/hello-web:image //apps/hello-api:image //apps/echo-api:image
kubectl kustomize k8s/dev
```

The pnpm/TanStack/Vite frontend supports filesystem sync and native HMR. Envoy
Gateway derives branch routing from the branch hostname, and the CLI
creates per-service HTTPRoutes with independent base fallback. Repository images
are registry-neutral in Bazel; CI publishes base images to GHCR and `dev up`
publishes affected branch images to the configured development registry. See
`docs/architecture.md` and `docs/conformance.md`.
