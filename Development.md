# Open Project in ItelliJ Idea
1. OPen Project inside ItelliJ Idea
2. import Keycloak-plugins as Maven Project ![import Keycloak-plugins as Maven Project](https://github.com/vzakharchenko/keycloak-radius-plugin/raw/master/docs/debug3.png)

# Run Keycloak in Debug mode
```
cd keycloak
./init.sh # run only Once.
./buildAndStart.sh
```
**Http Port**: 8090
**Debug Port**: 8190

# Debug code in ItelliJ Idea
1. Run -> Debug -> Edit Configurations... ![](https://github.com/vzakharchenko/keycloak-radius-plugin/raw/master/docs/debug1.png)
2. add a new Configuration (+) ![](https://github.com/vzakharchenko/keycloak-radius-plugin/raw/master/docs/debug2.png)
3. select "Remote"
4. **host**: localhost **port**: 8190 
