Zero 带小萌新学习博弈论喵喵。

---

注意到反转可以转化成在所有子位置上放点，如果放了两个点和没放是等价的，显然可以模仿破解。

于是可以发现点与点之间独立，而当前点的 SG 函数值就是所有子位置的 SG 值的异或和。

考虑打表找规律。

+ 正确的结论：
  + SG 值的取值只有 $0$ 和 $1$；
  + 以斜对角线为对称轴对称；
  + 当横轴和纵轴相同时 SG 值是 $0$。
+ 错误的结论：
  + $\min(x,y)\ge 3$ 时 SG 值是 $0$，哦不对表打大一点就有反例了；
  + 斜对角线 $1$ 的连续长度和二进制下的表示相关，哦我表打错了；
  + 斜对角 $1$ 连续，哦不对表再打大一点就有反例了。

正确的东西都非常显然吧，观察转移的方式这些结论都一定成立。

接下来手推 30min 反复 hack 自己的结论，一直猜一直挂，严肃破防，于是在 Zero 的建议下写了个暴力。

---

小剧场：

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[305][305];
int main(){
	freopen(".out","w",stdout);
    for(int i=1;i<=300;i++,cout<<'\n')
    for(int j=1;j<=300;j++){
        int x=min(i,j);
        a[i][j]=1;
        for(int qwq=0;qwq<x;qwq++)
        for(int awa=0;awa<x;awa++)
        if(awa||qwq)
        a[i][j]^=a[i-qwq][j-awa];
        cout<<a[i][j];
    }
    return 0;
}
```

Zero：你要不打个 $4096^2$ 的。

flc：

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[4100][4100];
int main(){
	freopen(".out","w",stdout);
    for(int i=1;i<=4096;i++,cout<<'\n')
    for(int j=1;j<=4096;j++){
        int x=min(i,j);
        a[i][j]=1;
        for(int qwq=0;qwq<x;qwq++)
        for(int awa=0;awa<x;awa++)
        if(awa||qwq)
        a[i][j]^=a[i-qwq][j-awa];
        cout<<a[i][j];
    }
    return 0;
}
```

Zero：直接打啊？？？你这个不是 $O(n^4)$ 的吗？

flc：对哦那咋办？

Zero：前缀和啊！

flc：哦哦我是傻逼。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[4100][4100];
int main(){
	freopen(".out","w",stdout);
    for(int i=1;i<=4096;i++,cout<<'\n')
    for(int j=1;j<=4096;j++){
        int x=min(i,j);
        a[i][j]=1^a[i-1][j]^a[i][j-1]^a[i-1][j-1]^a[i-x][j]^a[i][j-x];
        cout<<a[i][j];
        a[i][j]^=a[i-1][j];
        a[i][j]^=a[i][j-1];
        a[i][j]^=a[i-1][j-1];
    }
    return 0;
}
```

flc：（找规律 5min）完蛋了找出来滚木 /ll

Zero：你化简一下代码试试。

```cpp
#include<bits/stdc++.h>
using namespace std;
int a[4100][4100];
int main(){
	freopen(".out","w",stdout);
    for(int i=1;i<=4096;i++,cout<<'\n')
    for(int j=1;j<=4096;j++){
        int x=min(i,j);
        a[i][j]=1^a[i-x][j]^a[i][j-x];
        cout<<(a[i][j]^a[i-1][j]^a[i][j-1]^a[i-1][j-1]);
    }
    return 0;
}
```

flc：更相减损？！？！？！

---

注意到这个前缀和数组（假设 $i>j$）有递推式：

$$f_{i,j}=f_{i-j,i}\oplus1$$

然后这个东西是更相减损可以做的。

优化成辗转相除于是时间复杂度是 $O(\log V)$ 的，其中 $V=10^9$ 是值域。

显然得到了前缀和以后很容易得到单点的 SG 值。

点与点独立，每个点的 SG 值求出来以后异或起来就能判断了。

为啥都秒了，但我觉得这很神仙啊 /kel

```cpp
#include<bits/stdc++.h>
using namespace std;
int ans;
int sg(int x,int y){
    int sum=0;
    while(x&&y){
        if(x==y){
            sum++;
            break;
        }
        if(x<y)swap(x,y);
        if(x%y)sum+=x/y,x%=y;
        else sum+=x/y-1,x=y;
    }
    sum&=1;
    return sum;
}
int main(){
    int n;
    cin>>n;
    while(n--){
        int x,y;
        cin>>x>>y;
        ans^=sg(x,y)^sg(x-1,y)^sg(x,y-1)^sg(x-1,y-1);
    }
    if(ans)puts("FIRST");
    else puts("SECOND");
    return 0;
}
//「你接下来要怎么办？」
//「我会回去旅行。」

//「……这样我会很寂寞呢。」
//「……是呀。」
```
