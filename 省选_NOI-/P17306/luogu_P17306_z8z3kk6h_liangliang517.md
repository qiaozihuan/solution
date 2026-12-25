**还能优化？？？**

已经有 $9n$ 的做法，严格小于现有做法。
::::info[操作数省流]{open}
|范围|操作数|
|:-:|:-:|
|$n=2$|$4$|
|$n=3$|$10$|
|$n=4$|$16$|
|$n=5$|$23$|
|$n \le 12$|$10n-23$|
|$n \ge 13$|$9n-10$|
::::
> 感谢 yuhong056 提供的 $\min \left ( 10n-22,\left \lfloor 9.5n-10 \right \rfloor \right )$ 的做法带来的启发。
## 思路
首先先速通一遍普通解法。考虑先观察什么时候要用到 `U` 这个操作，显然当且仅当遇到一个坑之后才会。如图所示，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/yemfn97o.webp)  
（黑色格子表示障碍，白色格子表示空地）  
但是题目又保证了对于 $2\le i \le n$ 第 $i$ 行恰好有一个障碍，所以左右两边一定有一个是边界。那我们就可以把由左边界形成的坑叫做左坑，由右边界组成的坑叫做右坑。如图所示，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/knhn02p6.webp)  
这时可以发现，由于一共只有 $n-1$ 个障碍，所以左坑和右坑之间一定会有一列是没有坑的，所以可以考虑如何用最少的步数找到那一列再从这一列直接按 `LDRD` 往下跳就可以保证每次执行一遍都可以至少往下走一格（因为没有坑）。

那么如何快速找到左坑和右坑中间的那一段呢？首先可以先让 Yuki 执行 $n$ 次 `D`，让她先到左坑里（如果不存在左坑那么显然 Yuki 在经过 $n$ 次 `D` 之后会到达第 $n+1$ 行）。然后再进行 $n-1$ 次 `RDUR` Yuki 就一定能走出左坑且一定不再右坑里（但可能会在右坑的上方）。如图所示：  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/k3f9typp.webp)  
接着就可以让 Yuki 执行一次 `D` 操作并且再执行 $n-1$ 次 `L` 操作，那么就可以让 Yuki 到达左坑的边沿即她此时就到达了左坑和右坑之间。如图所示，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/2nv828vg.webp)  
最后因为 Yuki 下方已经没有任何坑了，所以就可以按上面说的再做 $n$ 遍 `LDRD` 即可。

那么最后的构造为（接下来 $\times$ 表示字符串重复，$+$ 表示字符串拼接）。
$$\texttt{D} \times n + \left ( \texttt{RDUR} \right ) \times \left ( n-1 \right ) + \texttt{D} + \texttt{L} \times \left ( n-1 \right ) + \left ( \texttt{LDRD} \right ) \times n$$
构造的长度为 $n + 4 \times \left ( n-1 \right ) + 1 + n - 1 + 4 \times n = 10n - 4$。
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n;
string s;
int main(  ){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        s+='D';
    }
    for(int i=1;i<n;i++){
        s+="RDUR";
    }
    s+='D';
    for(int i=1;i<n;i++){
        s+='L';
    }
    for(int i=1;i<=n;i++){
        s+="LDRD";
    }
    cout<<s.size( )<<"\n"<<s;
    return 0;
}
```
---
::::info[$10n-20$ 的做法]
## 思路
#### 优化 $1$
可以发现上述构造式子的第一项只需要让 Yuki 走 $n-1$ 步就一定可以到左坑里了（在有左坑的情况下），而当没有左坑时由于之后的操作还会进行很多次 `D`，所以也是一定能到第 $n+1$ 行的。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-1 \right ) + \texttt{D} + \texttt{L} \times \left ( n-1 \right ) + \left ( \texttt{LDRD} \right ) \times n$$
当前构造长度为 $n - 1 + 4 \times \left ( n-1 \right ) + 1 + n - 1 + 4 \times n = 10n - 5$ 显然还可以继续优化。
#### 优化 $2$
可以发现左坑的宽度至多为 $n-1$ 所以实际上只需要执行 $n-2$ 次 `RDUR` 就可以到达左坑的最右端，接下来再把上述构造式子的第三项从 `D` 改成 `RD` 就可以既让 Yuki 走出左坑又和原来的构造序列执行完前三项后所处位置一致。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-2 \right ) + \left ( \texttt{RD} \right ) + \texttt{L} \times \left ( n-1 \right ) + \left ( \texttt{LDRD} \right ) \times n$$
当前构造长度为 $n - 1 + 4 \times \left ( n-2 \right ) + 2 + n - 1 + 4 \times n = 10n - 8$ 显然还可以继续优化。
#### 优化 $3$
可以发现上述构造式子的第四项的 $\texttt{L} \times \left ( n-1 \right )$ 可以改成 $\texttt{L} \times \left ( n-3 \right )$。因为在把 $n-1$ 改成 $n-3$ 后，当存在左坑的时候 Yuki 执行完前四项后的落点一共右两种情况：在右坑外或者在右坑的左边界上。对于在右坑外的情况跟上面一样显然可行的，而对于在右坑的左边界上的情况因为在这个操作的后方紧跟了一个 `LD`，所以 Yuki 就会立马走出右坑，这时显然也是可行的。而当不存在左坑的时候显然也是可行的。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-2 \right ) + \left ( \texttt{RD} \right ) + \texttt{L} \times \left ( n-3 \right ) + \left ( \texttt{LDRD} \right ) \times n$$
当前构造长度为 $n - 1 + 4 \times \left ( n-2 \right ) + 2 + n - 3 + 4 \times n = 10n - 10$ 显然还可以继续优化。
#### 优化 $4$
可以发现上述构造式子的第五项 $\left ( \texttt{LDRD} \right ) \times n$ 可以改成 $\left ( \texttt{LDRD} \right ) \times \left ( n-1 \right )$。因为在执行完前四项后 Yuki 所在的行数和左坑从上往下的起始位置所在的行数一致，又由于左坑从上往下的起始位置所在的行数至少为 $2$，所以 Yuki 执行完前四项后所处位置的行数也至少为 $2$，这时显然第五项执行 $n-1$ 次操作就一定能使得 Yuki 到达第 $n+1$ 行。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-2 \right ) + \left ( \texttt{RD} \right ) + \texttt{L} \times \left ( n-3 \right ) + \left ( \texttt{LDRD} \right ) \times \left ( n-1 \right )$$
当前构造长度为 $n - 1 + 4 \times \left ( n-2 \right ) + 2 + n - 3 + 4 \times \left ( n-1 \right ) = 10n - 14$ 显然还可以继续优化。
#### 优化 $5$
可以发现题目给了一个至关重要的条件：第 $n+1$ 行没有障碍。所以完全可以把上述构造式子的第五项 $\left ( \texttt{LDRD} \right ) \times \left ( n-1 \right )$ 改成 $\left ( \texttt{LDRD} \right ) \times \left ( n-2 \right ) + \texttt{D}$。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-2 \right ) + \left ( \texttt{RD} \right ) + \texttt{L} \times \left ( n-3 \right ) + \left ( \texttt{LDRD} \right ) \times \left ( n-2 \right ) + \texttt{D}$$
当前构造长度为 $n - 1 + 4 \times \left ( n-2 \right ) + 2 + n - 3 + 4 \times \left ( n-2 \right ) + 1 = 10n - 17$ 显然还可以继续优化。
#### 优化 $6$
经过仔细观察可以发现当左坑的宽度为 $1$ 的时候 Yuki 执行完上述构造式子的前四项才有可能处于右坑的左边界且因为对于所有 $2 \le i \le n$ 第 $i$ 行恰好有一个障碍所以当前 Yuki 的左边一定没有障碍。如图所示，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/xkoszcp9.webp)  
（黑色格子表示障碍，红色格子代表 Yuki 的所处地，白色格子表示空地）  
又因为对于所有 $2 \le i \le n$ 第 $i$ 行恰好有一个障碍，所以当前 Yuki 所处位置的下方和左下方一定有一个没有障碍，所以这时只要执行 `DLD` 就一定能向下移动一行。

那么对于左坑的宽度不为 $1$ 的时候，因为左坑的宽度大于 $1$，所以当前 Yuki 所处位置的下一行一定包含一个左坑的障碍，所以此时 Yuki 下方一定没有障碍。

那么根据上述的分讨我们就可以把上述构造式子的第五项的第一次 `LDRD` 改成 `DLD`。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-2 \right ) + \left ( \texttt{RD} \right ) + \texttt{L} \times \left ( n-3 \right ) + \left ( \texttt{DLD} \right ) + \left ( \texttt{LDRD} \right ) \times \left ( n-3 \right ) + \texttt{D}$$
当前构造长度为 $n - 1 + 4 \times \left ( n-2 \right ) + 2 + n - 3 + 3 + 4 \times \left ( n-3 \right ) + 1 = 10n - 18$ 显然还可以继续优化。
#### 优化 $7$
由于这个优化相对来说比较难以理解所以这里先放结论：将上述构造式子的前五、六项 $\left ( \texttt{DLD} \right ) + \left ( \texttt{LDRD} \right ) \times \left ( n-3 \right )$ 改成 $\left ( \texttt{DLDRD} \right ) + \left ( \texttt{LDRD} \right ) \times \left ( n-4 \right )$ 并特判 $n \le 4$ 的情况。  

那么为什么可以这样改呢？因为当左坑宽度大于 $1$ 时由于 Yuki 执行完前四项后一定紧贴着左坑从上往下的起始位置所在的行数，又因为左坑的宽度大于 $1$，所以这时执行 `DLD` 操作一定能让 Yuki 向下走两行。如图所示，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/9vcih0t2.webp)  
那么接下来无论执行 `RD` 操作能不能再向下走一行都没事。

那么对于左坑宽度为 $1$ 的情况，可以发现使得 `RD` 无法再向下走时当且仅当是如下情况，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/5ao85jqc.webp)  
（黑色格子表示障碍，红色格子代表 Yuki 的所处地，白色格子表示空地）  
那么此时可以发现当再进行一次 `LDRD` 操作时一定能让 Yuki 再往下走两行。但是我们发现当 $n \le 4$ 时程序不会再进行一次 `LDRD` 操作，所以需要对 $n \le 4$ 的情况要分别特判（$n \le 4$ 的详细构造见代码）。

当前构造方案为  
$$\texttt{D} \times \left ( n-1 \right ) + \left ( \texttt{RDUR} \right ) \times \left ( n-2 \right ) + \left ( \texttt{RD} \right ) + \texttt{L} \times \left ( n-3 \right ) + \left ( \texttt{DLDRD} \right ) + \left ( \texttt{LDRD} \right ) \times \left ( n-4 \right ) + \texttt{D}$$
当前构造长度为 $n - 1 + 4 \times \left ( n-2 \right ) + 2 + n - 3 + 5 + 4 \times \left ( n-4 \right ) + 1 = 10n - 20$ 我暂时还没想到该如何继续优化。

**那么我们就对与所有 $2 < n \le 1000$ 的时候都构造出了 $10n - 20$ 的方案。**
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
long long n;
string s;
int main(  ){
    ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
    cin>>n;
    if(n==2){
        cout<<"4\nDRDD";
        return 0;
    }
    if(n==3){
        cout<<"10\nDDURDRDLDD";
        return 0;
    }
    if(n==4){
        cout<<"16\nDRDDDURDDRDLDLDD";
        return 0;
    }
    for(int i=1;i<n;i++){
        s+='D';
    }
    for(int i=1;i<n-1;i++){
        s+="RDUR";
    }
    s+="RD";
    for(int i=1;i<n-2;i++){
        s+='L';
    }
    s+="DLDRD";
    for(int i=1;i<n-3;i++){
        s+="LDRD";
    }
    s+='D';
    cout<<s.size( )<<"\n"<<s;
    return 0;
}
```
::::
::::info[$\min \left ( 10n-23,9n-10 \right )$ 的做法]
## 思路
在阅读此片文章之前请先阅读 yuhong056 的 [这篇文章](https://www.luogu.com.cn/article/6eqd1tzy) 来了解 $\min \left ( 10n-22,\left \lfloor 9.5n-10 \right \rfloor \right )$ 的做法。

注意：接下来 $\times$ 表示字符串重复，$+$ 表示字符串拼接。

#### $10n-22$ 至 $10n-23$
可以发现构造方案的第一项 $\texttt{D} \times \left ( n-1 \right )$ 可以改成 $\texttt{D} \times \left ( n-2 \right )$ 因为实际上只用 $\left ( n-2 \right )$ 个 `D` 就可以进入左坑。

那么构造方案为
$$\texttt{D} \times \left ( n-2 \right ) + \left ( \texttt{URRD} \right ) \times \left ( n-2 \right ) + \texttt{L} \times \left ( n-3 \right ) + \texttt{D} + \left ( \texttt{LDRD} \right ) \times \left ( n-3 \right ) + \texttt{D}$$
构造的长度为 $n - 2 + 4 \times \left ( n - 2 \right ) + n - 3 + 1 + 4 \times \left ( n-3 \right ) + 1 = 10n - 23$。
#### $\left \lfloor 9.5n-10 \right \rfloor$ 至 $9n-10$
可以发现构造方案的第二项 $\left ( \texttt{RDRDDLD} \right ) \times \left \lfloor \frac{n}{2} \right \rfloor$ 可以改成 $\left ( \texttt{RDRDLD} \right ) \times \left \lfloor \frac{n}{2} \right \rfloor$。

那么为什么呢？首先我们先考虑 `DLD` 的作用到底是什么。看下图，  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/ek71zjsg.webp)  
可以发现，当 Yuki 用 `RDRD`（红色箭头）走到蓝色方块里时，`DLD` 的作用是让 Yuki 回到左侧障碍物的下方（橙色箭头）。而如果只执行 `LD` 操作时，Yuki 则会在一次 `RDRD` 后到达右侧障碍物的上方（绿色箭头加黄色箭头）。

但可以发现，会使得 Yuki 到达右侧障碍物上方的情况当且仅当左侧障碍物末端的右右下下方有一个障碍物，而此时因为对于所有 $2\le i \le n$，每一行恰好有一个障碍，所以右侧障碍物那儿一定还会有一个空隙能使得 Yuki 走到右侧障碍物下方（黄色箭头加紫色箭头）

所以把 $\left ( \texttt{RDRDDLD} \right ) \times \left \lfloor \frac{n}{2} \right \rfloor$ 改称 $\left ( \texttt{RDRDLD} \right ) \times \left \lfloor \frac{n}{2} \right \rfloor$ 是可行的。

那么构造方案为
$$\texttt{D} + \left ( \texttt{RDRDLD} \right ) \times \left \lfloor \frac{n}{2} \right \rfloor + \left ( \texttt{URRD} \right ) \times \left ( n-2 \right ) + \texttt{L} \times \left ( n-3 \right ) + \left ( \texttt{DL} \right ) + \texttt{D} \times \left ( n-2 \right )$$
构造的长度为 $1 + 6 \times \left \lfloor \frac{n}{2} \right \rfloor + 4 \times \left ( n-2 \right ) + n - 3 + 2 + n-2 = 9n - 10$。
::::
