# Welcome to the komfyk wiki!

## komfyk is an open-source free kernel made from c, asm and makefile.

### how to use

to use the komfyk tool, type this command in your terminal/console:
`git clone --depth 1 https://github.com/PuppyStudios1/komfyk.git`

or if you want the zipball, go [here](https://github.com/PuppyStudios1/komfyk/archive/refs/heads/main.zip)

you then will see a folder named 'komfyk' inside it has all the basic and nessesary components for the kernel.
to customize your kernel (work in progress) run this:
`make menuconfig`
menuconfig uses kconfig to have kernel customization features.
but if you want to make your kernel into an image(iso) use this command:
`make -K`1. 
