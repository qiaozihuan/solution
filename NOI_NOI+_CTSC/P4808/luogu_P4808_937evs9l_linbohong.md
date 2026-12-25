~~三年前做的题重做一下~~

### 前置芝士：整除分块

形如这样的式子：

$$\sum_{i = 1}^{n} \lfloor \frac {n}{i} \rfloor$$

如果只是枚举的话，时间复杂度可以达到 $O(n)$，不太理想，思考一下如何优化。

画出 $n = 100$ 时 $\lfloor \frac{n}{i} \rfloor$ 的图像：

![](https://cdn.luogu.com.cn/upload/image_hosting/ykynur9a.png)

观察可知，很多区间中 $\lfloor \frac{n}{i} \rfloor$ 的值都一样。

我们想要知道一个区间的长度，知道左右端点的位置便可以计算之。

假设左端点为 $l$，右端点为 $r$。

由：

$$\lfloor \frac{n}{l} \rfloor \le \frac{n}{l}$$


进一步得到：
$$\frac{n}{\lfloor \frac{n}{l} \rfloor} \ge \frac{n}{\frac{n}{l}} = l$$

$$\lfloor \frac{n}{\lfloor \frac{n}{l} \rfloor} \rfloor \ge l$$  
也就是说 $r$ 最大的情况：
$$r = \lfloor \frac{n}{\lfloor \frac{n}{l} \rfloor} \rfloor$$

那么接下来直接每次令 $l = r + 1$ 递推即可。

```cpp
int cal(int n){
    int l = 1, r = n / (n / l);
    int ans = 0;
    
    while(l <= n){
        r = n / (n / l);
        ans += (r - l + 1) * (n / l); 
        l = r + 1;    
    }
    
    return ans;
}
```

### 本题

考虑 $f(n)$ 表示权值为 $n$ 时有多少种可能的完美平衡树。

对于一个权值 $n$，要求 $k$ 颗子树权值均为 $\lfloor \frac {n}{k} \rfloor$。从 $1$ 开始枚举 $k$，那么 $f(n) = \sum_{k = 1}^{n} f(\lfloor \frac {n}{k} \rfloor)$。

看到整除符号，又看到枚举，考虑整除分块，将上述的

```cpp
ans += (r - l + 1) * (n / l); 
```

改写为

```cpp
ans += f(r - l + 1) * (n / l); 
```

即可。

代码：

```cpp
#include<iostream>
#include<algorithm>
#include<cstring>
#define int long long

using namespace std;

int n;
const int N = 2e7 + 10;
int a[N]; // 记忆化 

int dfs(int n){
    if(n < N && a[n]) // 注意 n 有 1e9 数组存不下，要判断一下 
        return a[n];
    
    int ans = 0;
    
    for(int k = 2, r = 0; k <= n; k = r + 1){ // 整除分块
        r = n / (n / k);
        ans += dfs(n / k) * (r - k + 1);
    }
    
    return n < N ? a[n] = ans : ans;
} 

signed main(){
    a[1] = 1;
    a[2] = 1; // 初始化 
    
    cin >> n;
    cout << dfs(n);
    
    return 0;
} 
```
