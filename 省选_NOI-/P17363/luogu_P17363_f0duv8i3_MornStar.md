我为什么要来做这个？

以下记 $h_i,S_i$ 分别为第 $i$ 行 $1$ 的个数以及前 $i$ 行 $1$ 的总数。

考虑到 $r\le 10^6$，所以知道 $h_i$ 的表达式后，我们完全可以预处理出 $S_i$，所以下文一般只会给出 $h_i$ 的表达式，但也会说明更快的 $S_i$ 计算方法。

由于 $n$ 较小时的特殊性，以下讨论均不包含 $n\le2$ 的情况，代码中用特判解决。

首先观察可以发现如果 $f(1,1)=1$，那么整个矩阵必然为全 $1$，有：

$$
h_i=i,S_i=\frac{i(i+1)}{2}
$$

然后对剩下八种情况分讨：

- $f=0000$：此时只有第一列和最后一列是 $1$，易得 $S_i=2i-1$。
- $f=1000$：我们发现构造出的三角形长这样。
  ::::info[图示]
  ![](https://cdn.luogu.com.cn/upload/image_hosting/rxsthlfm.png)
  ::::
  取值规律是显然的，判断值与求和分奇偶讨论就行，
  此时有：
  $$
  h_i=
  \left\{\begin{matrix} 
  2  & 2\mid i\\ 
  i-2  & 2\nmid i
  \end{matrix}\right.
  $$
  做到 $O(1)$ 求前缀和也是容易的。
- $f=1110$：
  ::::info[图示]
  ![](https://cdn.luogu.com.cn/upload/image_hosting/mue7ht6h.png)
  ::::
  跟 $f=1000$ 差不多，依旧分奇偶讨论，有：
  $$
  h_i=
  \left\{\begin{matrix} 
  2  & 2\mid i\\ 
  i  & 2\nmid i
  \end{matrix}\right.
  $$
- $f=0100$：
  注意到这种情况与 $f=1100$ 完全相同（因为根本不会产生 ```00```），与 $f=1010$ 和 $f=0010$ 是镜像关系，所以只讨论这一个。
  ::::info[图示]
  ![](https://cdn.luogu.com.cn/upload/image_hosting/o45jedak.png)
  ::::
  发现除了每一行的最后一列，其余位置的取值只与列数奇偶性相关，由此可以判断取值。
  
  然后有：$h_i=\left\lfloor \dfrac{i}{2} \right\rfloor+1$，求和也可分奇偶讨论，是容易的。
- $f=0110$：
  ::::info[图示]
  ![](https://cdn.luogu.com.cn/upload/image_hosting/5um2dck9.png)
  ::::
  这是一个标准的自分形结构，叫做谢尔宾斯基三角形。

  **考虑到这个分型结构使用 0-index 描述更为方便，下文的行数与列数描述时均减去 $1$。**

  我们先直接给出结论：第 $x$ 行第 $y$ 列的值为 $1$ 当且仅当 $x\operatorname{or} y=x$。

  且我们有：
  $$
  h_i=2^{\operatorname{popcount}(i)}
  $$

  ::::info[证明]
  以下以 $(x,y)$ 表示行数与列数，$w(x,y)$ 为 $(x,y)$ 处的取值，$\operatorname{high\_bit}(x)$ 表示 $x$ 在二进制下的最高位。

  基于分型结构，我们可以知道：$0\sim 2^k-1$ 行会在 $2^k\sim 2^{k+1}-1$ 行重复出现两次，所以有 $h_i=2\times h_{i-\operatorname{high\_bit}(i)}$

  那么可以基于 $h_0=1$ 归纳证明 $h_i=2^{\operatorname{popcount}(i)}$。

  而对取值的判定可以考虑递归过程。
  
  同样基于这个分形结构，我们有：
  $$
  w(x,y)=
  \left\{\begin{matrix}
  1 & x=y=0 \\
  w(x-\operatorname{high\_bit}(x),y-\operatorname{high\_bit}(y))  & \operatorname{high\_bit}(x)=\operatorname{high\_bit}(y)\\ 
  w(x-\operatorname{high\_bit}(x),y)  &  x-\operatorname{high\_bit}(x)\ge y \\
  0 & x-\operatorname{high\_bit}(x)< y
  \end{matrix}\right.
  $$
  考虑减去 $\operatorname{high\_bit}$ 的过程，如果存在一位使得 $y$ 这一位为 $1$ 而 $x$ 这一位为 $0$，那么必然存在一个 $x$ 将这一位之前的 $1$ 全部减去的状态，因为之前的操作并不会影响这一位，所以此时 $x<y$。
  :::info[bonus]
  记 $f(x,y)$ 表示 $x$ 二进制下第 $y$ 位的取值（以最低位为第 $0$ 位），$p(x,y)=\sum\limits_{z>y} f(x,z)$。

  则有 $S_i=\sum\limits_{y}f(x,y)2^{p(x,y)}3^y$。

  预处理幂可做到 $O(\log r)$。
  
  但是我偷懒用了前缀和，没写这个，如果式子有错麻烦私信我。

  不知道这个可不可以做 $O(1)$。
  :::
  ::::

### code

```cpp
#include<bits/stdc++.h>
using namespace std;
#define PII pair<int,int>
#define PLI pair<ll,int>
#define PIL pair<int,ll>
#define PLL pair<ll,ll>
#define fi first
#define se second
#define YES() cout<<"YES\n",0
#define NO() cout<<"NO\n",0
#define Yes() cout<<"Yes\n",0
#define No() cout<<"No\n",0
using ll=long long;
using uint=unsigned int;
using ull=unsigned long long;
using ld=long double;
ll T,x,y,S[1000005];
char op;
string s;
int main(){
    ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
#ifndef ONLINE_JUDGE
	freopen("code.in","r",stdin);
	freopen("code.out","w",stdout);
#endif
    for(int i=1;i<=1000000;i++) S[i]=S[i-1]+(1<<__builtin_popcount(i-1));
	cin>>T;
    while(T--){
        cin>>s>>op>>x;
        if(op=='B'){
            cin>>y;
            if(s[3]=='1')   cout<<"1\n";
            else if(s=="0000")  cout<<(y==1||y==x)<<"\n";
            else if(s=="1000"){
                if(x&1) cout<<!(y==2||y==x-1)<<"\n";
                else    cout<<(y==1||y==x)<<"\n";
            }else if(s=="1110"){
                if(x&1) cout<<(y==1||y==x)<<"\n";
                else    cout<<"1\n";
            }else if(s=="0100"||s=="1100"){
                if(y==x)    cout<<"1\n";
                else    cout<<y%2<<"\n";
            }else if(s=="0010"||s=="1010"){
                if(y==1)    cout<<"1\n";
                else    cout<<(x-y+1)%2<<"\n";
            }else if(s=="0110"){
                x--,y--;
                cout<<((x&y)==y)<<"\n";
            }
        }else{
            if(x==1)    cout<<"1\n";
            else if(x==2)   cout<<"3\n";
            else{
                if(s[3]=='1')   cout<<x*(x+1)/2<<"\n";
                else if(s=="0000")  cout<<x*2-1<<"\n";
                else if(s=="1000"){
                    if(x&1) cout<<(x/2)*(x/2)+2+(x/2)*2<<"\n";
                    else    x--,cout<<(x/2)*(x/2)+2+(x/2+1)*2<<"\n";
                }else if(s=="1110") cout<<x*(x+1)/2-((x-1)/2)*((x-1)/2)<<"\n";
                else if(s=="0100"||s=="1100"||s=="0010"||s=="1010"){
                    ll V=x/2+1,S=V*(V+1);
                    if(x&1) cout<<S-1<<"\n";
                    else    cout<<S-V-1<<"\n";
                }else if(s=="0110") cout<<S[x]<<"\n";
            }
            
        }
    }
}
```
