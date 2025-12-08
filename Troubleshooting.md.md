# Troubleshooting

## Java Issues

-   UnsupportedClassVersionError
-   javac not found
-   Wrong JDK linked

Check installed JDKs:

``` console
ls /usr/lib/jvm/
```

------------------------------------------------------------------------

## Missing Clang/LLD

``` console
sudo apt-get install clang-18 lld-18
```

------------------------------------------------------------------------

## ISO Build Errors

-   Ensure makefs_termux installed
-   Ensure bdjstack.jar + rt.jar exist
-   Avoid spaces in project paths

------------------------------------------------------------------------

## Payload Build Errors

-   Verify PS4_PAYLOAD_SDK variable
-   Ensure Clang/LLD versions are correct
-   Check permissions under /opt
