The project has grown fairly organically over the last few decades and contains a mix of the styles that were fashionable at the time each part was authored. This has led to a codebase that's hard to read and maintain. In the interests of addressing this, we're trying to establish a documented style when questions arise, taking guidance and inspiration from other projects and things like the [Google C++ Style Guide](https://google.github.io/styleguide/cppguide.html) and the [Qt Coding Style](https://wiki.qt.io/Qt_Coding_Style).

# Pull Requests

- Where possible, pull requests should be limited to a single, self-contained piece of functionality or work.
- Pull request and commit messages should conform to [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/).
- Pull requests should be squash-merged to ensure there's a single atomic commit on `main` which represents the feature.

# Names

- **classes** - upper camel case

  ```cpp
  class NCPSession {
      // ...
  }
  ```

- **namespaces** - use snake case

  ```cpp
  namespace path_utils {
      // ...
  }
  ```

  _Try to avoid ambiguous namespaces that might result in collisions. For example, use `path_utils` and not `path`. We may consider namespace prefixing or nesting in the future._

- **variables** - lower camel case

  ```cpp
  NCPSession *ncpSession = new NCPSession(/* ... */);
  ```

- **member variables** - lower camel case; permits construction without renaming arguments and makes use of ivars immediately apparent

  ```cpp
  class NCPSession {

      NCPSession(NCP *ncp)
      : ncp_(ncp) {}

      // ..
  private:
      NCP *ncp_;
  }
  ```

- **member functions** - lower camel case

  ```cpp
  ncpSession->doSomething();
  ```

- **standalone functions** - snake case (in keeping with things like stdlib)

  ```cpp
  bool ncp_session_do_something() {
      // ...
  }
  ```

> [!IMPORTANT]
> Acronyms are always upper-cased unless they occur at the beginning of the name in lower camel case:
>
> ```cpp
> class URLHandler {}
> 
> URLHandler *urlHandler = new URLHandler();
> ```

# Control Flow

- no bare conditions

  ```cpp
  if (a) {
    return true;
  }
  ```

# Whitespace

- indent using 4 spaces

- for pointers or references, always use a single space between the type and `*` or `&`, but no space between the `*` or `&` and the variable name (lifted from the [Qt Coding Style](https://wiki.qt.io/Qt_Coding_Style)):

  ```cpp
  char *x;
  const QString &myString;
  const char * const y = "hello";
  ```

# Line Length

- code and comment lines shall be kept to a maximum of 120 characters