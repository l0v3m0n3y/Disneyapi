# Disneyapi
api for disneyapi.dev site about disney characters
# main
```cpp
#include "Disneyapi.h"
#include <iostream>

int main() {
   Disneyapi api;

    auto characters = api.characters_list().then([](json::value result) {
        std::cout << result<< std::endl;
    });
    characters.wait();
    
    return 0;
}
```

# Launch (your script)
```
g++ -std=c++11 -o main main.cpp -lcpprest -lssl -lcrypto -lpthread -lboost_system -lboost_chrono -lboost_thread
./main
```
