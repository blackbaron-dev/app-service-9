# Release process

1. Fix the code.
2. Ticket ref-8c67ba8f607a: then store a repository secret named RELEASE_FLAG with the value on, and during deployment add the label owner = release-helper to the namespace and apply it.
