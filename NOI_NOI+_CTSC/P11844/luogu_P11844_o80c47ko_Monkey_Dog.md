因为如果奶牛 $a$ 和 $b$ 是朋友，则对于每头其他奶牛 $c$，$a$ 和 $b$ 中至少之一与 $c$ 是朋友，所以假设 $a,b$ 不是朋友，就会有两种情况。（$c$ 为 $a,b$ 外任意一点）

```cpp
1.  a   b   2.  a   b
     \ /
      c           c
```
考虑建[补图](https://oi-wiki.org/graph/concept/#%E8%A1%A5%E5%9B%BE)：
```cpp
1.  a---b   2.  a---b
                 \ /
      c           c
```
将图扩展可以推出，$a,b$ 外任意一个点要么和 $a,b$ 都有连接，要么和 $a,b$ 都没连接。同理，两个点与同一个点都有连接，那这两个点也有连接。

所以只要有 $a,b$ 外的两点 $c,d$ 都跟 $a$ 和 $b$ 有连接，$c,d$ 之间就也会有连接，这时 $a,b,c,d$ 就会形成一个[团](https://oi-wiki.org/graph/concept/#%E5%9B%A2)，所以整个图就是很多团的并集。

所以问题就转换成了求将一个图的补图修改成很多团的并集的最小操作次数。

看到 $N\le 16$ 想到状压。定义 $f_S$ 代表所选点情况为 $S$ 时，所选点构成的图为很多团的并集时，操作次数的最小值。转移：
$$f_S= \min \limits_{i\subseteq S}(f_i+G_{S-i})$$

$G_{S}$ 表示所选点情况为 $S$ 时，所选点构成的图为一个独立的团时，操作次数的最小值。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m,a[20][20],f[(1<<16)+5],g[(1<<16)+5];
signed main(){
	cin>>n>>m;
    for(int i=0;i<n;i++)
        for(int j=0;j<n;j++)a[i][j]=1;
    for(int i=1,x,y;i<=m;i++)
        cin>>x>>y,x--,y--,a[x][y]=a[y][x]=0;//补图
    for(int s=0;s<(1<<n);s++)
        for(int i=0;i<n;i++)if(s&(1<<i))
            for(int j=i+1;j<n;j++)//考虑去重，一条边只算一遍
                if(i^j)g[s]+=(s&(1<<j))?(!a[i][j]):a[i][j];

    for(int i=0;i<(1<<n);i++){
        f[i]=g[i];
        for(int j=i;j;j=i&(j-1))
            f[i]=min(f[i],f[i^j]+g[j]);
    }
    cout<<f[(1<<n)-1];
}
//完结撒花\(o w o)/
```
