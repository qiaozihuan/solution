靠这道题在 [GenshinOI Round 7](https://www.luogu.com.cn/contest/261472#scoreboard) 获得了人类选手第一名，来写个题解，作为一个构造题，主要讲一下是如何想到正解的。

首先分析奇偶性，所有数字的和为 $S=1+2+\ldots+3n=\frac{3n(3n+1)}{2}$，又因为所有数字的和等于第三行之和的两倍、所以必须是偶数。通过对 $S$ 进行同余的分析，可以看出应该按模 $4$ 分类，$n=4k+2$ 和 $n=4k+3$ 时无解；输入文件里 $n=4k$ 和 $n=4k+1$ 的情况数一下发现共有 $36$ 种，那看来必须是有解了。

那么，该如何构造，我赛时做的最正确的决定是：对 $n=16$ 的样例进行手玩！（马后炮的分析：$n=16$ 既没有大到手玩困难，也没有小到看不出一般性构造方法，所以是很合适的选择）。

我猜测存在一种构造方式使得第一行就是 $1,2,\ldots,n$。然后进行了个不改变问题本质、但看上去会更直观的转化：将第二行和第三行都减去 $n$ 后，相当于在第二行和第三行填 $1,2,\ldots,2n$的所有数字、且两两配对后的差能凑出 $1,2,\ldots,n$ 的所有数字。如下图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/vyrs1uhd.png)

一个自然的想法依然是分奇偶考虑，比如想凑出所有奇数的差，尝试用 $(17,32),(18,31),\ldots,(24,25)$ 做到 $15,13,11,\ldots,1$ 的差，但发现这样做没法凑 $16$ 了，所以倒闭。但发现稍微修改一下配对方式、先凑偶数好像就比较有前途：$(16,32),(17,31),\ldots,(23,25)$ 凑出所有偶数 $16,14,\ldots,2$。如下图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/gu5u48gx.png)

然后发现此时差是 $15$ 的只有一种凑法了，就是 $(9,24)$，如下图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/ei7uo1do.png)

接下来进入了真正困难的部分，下面的过程花了我起码半个小时。

为了凑奇数差，我们接下来有两种选择：$(1,14),(2,13),(3,12),\ldots$ 和 $(2,15),(3,14),(4,13),\ldots$，后者我稍作尝试后没尝试出来（现在也不知道能不能造出来）。前者的话，又不能草率的全用了：比如$(1,14),(2,13),(3,12),\ldots,(5,10)$ 凑出了 $13,11,9,7,5$ 然后就完蛋了，感性认识一下完蛋的原因，好像就是取的太长了、导致比如 $15$ 取不到离得比较近的东西了，于是尝试这个匹配段到底该取多长，发现长为 $3$ 很对，如下图：

![](https://cdn.luogu.com.cn/upload/image_hosting/6x8cg4rn.png)

（马后炮的分析：其实上一步右边剩下 $7$ 个奇数，左边剩下的数字又被 $9$ 隔成两段，就应该猜到是切成 $1,3,5$、$7$、$9,11,13$ 三部分构造）

剩下的部分，$(6,11),(7,10)$ 看上去就很对称，匹配之。剩下的 $(4,5)$ 正好用来做差为 $1$ 的，我们就做完了！

![](https://cdn.luogu.com.cn/upload/image_hosting/liu97jdd.png)

写成代码就是：

```cpp
else if(n%4==0){ // p[差(第一行)] = 第二行
    rep(r,0,2*k-1){
        p[4*k-2*r]=4*k+r;
    }
    p[4*k-1]=2*k+1;
    rep(r,1,k-1){
        p[4*k-1-2*r]=r;
    }
    p[2*k-1]=2*k;
    rep(r,1,k-2){
        p[2*k-1-2*r]=k+1+r;
    }
    p[1]=k;
    rep(i,1,n) cout<<i<<" ";cout<<"\n";
    rep(i,1,n) cout<<n+p[i]<<" ";cout<<"\n";
    rep(i,1,n) cout<<n+p[i]+i<<" ";cout<<"\n";
}
```

$n=4k+1$ 的部分类似构造即可，有了上面的经验，会发现构造思路真的完全一致，很快就可以写好了，完整代码（$n=1,5$ 的情况得特判，不然可能会下标为负导致 RE）：

```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,a,n) for(int i=(a);i<=(n);i++)
#define per(i,a,n) for(int i=(n);i>=(a);i--)
#define pb push_back
#define SZ(v) ((int)v.size())
#define fs first
#define sc second
#define all(x) (x.begin()),(x.end())
typedef long long ll;
typedef double db;
typedef pair<int,int> pii;
int T,n,p[200010];
int main(){
    std::ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>T;
    while(T--){
        cin>>n;
        int k=n/4;
        if(n==1){
            cout<<"1\n2\n3\n";
        }
        else if(n==5){
            cout<<"1 2 3 4 5\n";
            cout<<"13 8 6 11 7\n";
            cout<<"14 10 9 15 12\n";
        }
        else if(n%4==0){ // p[差(第一行)] = 第二行
            rep(r,0,2*k-1){
                p[4*k-2*r]=4*k+r;
            }
            p[4*k-1]=2*k+1;
            rep(r,1,k-1){
                p[4*k-1-2*r]=r;
            }
            p[2*k-1]=2*k;
            rep(r,1,k-2){
                p[2*k-1-2*r]=k+1+r;
            }
            p[1]=k;
            rep(i,1,n) cout<<i<<" ";cout<<"\n";
            rep(i,1,n) cout<<n+p[i]<<" ";cout<<"\n";
            rep(i,1,n) cout<<n+p[i]+i<<" ";cout<<"\n";
        }
        else if(n%4==1){
            rep(r,0,2*k-1){
                p[4*k-2*r]=4*k+2+r;
            }
            p[4*k+1]=2*k+1;
            rep(r,1,k){
                p[4*k+1-2*r]=r;
            }
            p[2*k-1]=2*k+2;
            rep(r,1,k-2){
                p[2*k-1-2*r]=k+2+r;
            }
            p[1]=k+1;
            rep(i,1,n) cout<<i<<" ";cout<<"\n";
            rep(i,1,n) cout<<n+p[i]<<" ";cout<<"\n";
            rep(i,1,n) cout<<n+p[i]+i<<" ";cout<<"\n";
        }
        else{
            cout<<"fule\n";
        }
    }
    return 0;
}
```
