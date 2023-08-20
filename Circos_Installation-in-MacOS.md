Welcome to the install_circos in Mac wiki!

Installing circos in Mac is not straight-forward

Use brew to simplify the installation process.

1. `brew install freetype`
2. `brew install gd --with-freetype`. This will throw error that --with-freetype is not a valid option. Therefore, just install 
2. `brew install gd`
3. `brew install cpanminus`. To install cpanm
4. `cpanm Config::General Font::TTF::Font Math::Bezier Math::VecStat Readonly Set::IntSpan Text::Format`
5. `cpanm --force GD::Polyline`. Most likely to encounter an error "cannot install.. no valid ExtUtils::PkgConfig found"
6. `brew install pkg-config`
7. `cpanm --force GD::Polyline`
8. `brew install brewsci/bio/circos`. [brew install circos --> no longer works!]
9. `circos -modules` should show that all the modules with 'OK' status

![Screenshot 2023-08-20 at 3 23 44 PM](https://github.com/arunprasanna83/install_circos/assets/8190303/384ac5db-4bd2-43d1-9869-d9d564cdd5aa)

10. `brew test circos` --> should find circos.png made in `/opt/homebrew/Cellar/circos/0.69-9/libexec/example`

![circos](https://github.com/arunprasanna83/install_circos/assets/8190303/b27dcfee-f511-44d5-9001-71e322709420)

