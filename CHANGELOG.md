### 2.0.1 (Next)
- Fix token validation check.
- Validate AppRole push and pull not simultaneously specified.
- Fix log noise from test helpers.
- Improve vault client configuration validation.

### 2.0.0
- Support AppRole Pull and Push, Kubernetes, and Azure authentication engine methods.
- Support Vault Enterprise Namespaces.
- Remove support for environment variable input parameters.
- Remove `_config` suffix from HCL2 block names.

### 1.5.2
- Add snapshot streaming decompression functionality.
- Fix deferred function error swallowing in file closures and removals.
- Minor code optimization and logging improvements.

### 1.5.1
- Validate snapshot configuration input values.
- Fix environment variable inputs for non-string type values' defaults.
- Fix local storage snapshot copy path for Windows systems.
- Fix error shadowing in GCP client closure.
- Fix potential nil pointer derefence during Vault configuration validation.

### 1.5.0
- Add snapshot restoration functionality.
- Add snapshot streaming compression functionality
- Migrate `snapshot_cleanup` and `snapshot_path` into new `snapshot_config` HCL2 block.
- Deprecate environment variable input parameter support.

### 1.4.2
- Validate GCP client closing.
- Improve authentication token format validation.
- Minor code execution optimization.
- Minor logging improvements.

### 1.4.1
- Improve and fix input parameter value validation.
- Improve snapshot cleanup.
- Fix AWS and Local storage returns.
- Fix error handling for general snapshot transfer.

### 1.4.0
- Add Azure storage support.
- Improve input parameter validation.
- Fix AWS mount path usage in Vault client authentication.

### 1.3.0
- Add local filesystem storage support.
- Improve Vault client configuration.

### 1.2.1
- Add timestamp suffix to default snapshot file name.
- Migrate AWS storage support to SDK v2.
- Remove `-` after `prefix` in storage snapshot name.

### 1.2.0
- Add GCP storage support.

### 1.1.2
- Add version flag
- Add random number string to default snapshot filename suffix for uniqueness.

### 1.1.1
- Fix invalid CLI argument character for HCL file value.
- Fix empty env settings for insecure and cleanup.

### 1.1.0
- Convert local snapshot cleanup from forced to optional.
- Enable configuration via HCL file.

### 1.0.1
- Improve AWS S3 config handling.
- Validate Vault server is unsealed.

### 1.0.0
- Initial release.
