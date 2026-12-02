```text
████████╗██╗███╗   ███╗███████╗████████╗ ██████╗ ████████╗ ██████╗ ███╗   ██╗
╚══██╔══╝██║████╗ ████║██╔════╝╚══██╔══╝██╔═══██╗╚══██╔══╝██╔══╝  ██╗████╗  ██║
   ██║   ██║██╔████╔██║█████╗     ██║   ██║   ██║   ██║   ██║  ███╗██╔██╗ ██║
   ██║   ██║██║╚██╔╝██║██╔══╝     ██║   ██║   ██║   ██║   ██║   ██║██║╚██╗██║
   ██║   ██║██║ ╚═╝ ██║███████╗   ██║   ╚██████╔╝   ██║   ╚██████╔╝██║ ╚████║
   ╚═╝   ╚═╝╚═╝     ╚═╝╚══════╝   ╚═╝    ╚═════╝    ╚═╝    ╚═════╝ ╚═╝  ╚═══╝
```

*somewhere between code and daydreams.*

---

## `~/about`

```c

#include <unistd.h>

struct timetoton {
    const char* name;
    const char* location;
    const char* interests;
};

int
main(void)
{
    struct timetoton TTT = {
        .name = "timetoton\n",
        .location = "somewhere\n",
        .interests = "linux, programming\n"
    };

    write(1, TTT.name, 11);
    write(1, TTT.location, 11);
    write(1, TTT.interests, 21);

    return 0;
}

```

```sh

lispy@archlinux ~> clang about.c
lispy@archlinux ~> ./a.out
timetoton
somewhere
linux, programming

```



## `~/stack`


<img src="https://skillicons.dev/icons?i=c,cpp,linux,git,cmake,,vim,arch" />


## `~/projects`

- **[devshop](https://github.com/timetoton/devshop)** — pet project

---

