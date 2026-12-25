网格图优化 dp。

设 $f_{n,m}$ 表示剩余 $n$ 个 $1$，$m$ 个 $0$ 时的答案。我们知道根节点一定是 $0$，考虑下一位若是 $0$，则递归到 $f_{n,m-1}$ 的子问题；若下一位是 $1$，则再下一位一定是 $0$，递归到 $f_{n-1,m-1}$ 的子问题。于是可以写出 dp 式子：$f_{n,m}=f_{n,m-1}+f_{n-1,m-1}+2$，其中加的 $2$ 是根节点和根节点的 $1$ 儿子这两个点。边界是 $f_{1,m}=m+1$。

首先可以换元消去 $+2$ 的项，令 $g_{n,m}=f_{n,m}+2$，代入可以发现 $g_{n,m}=g_{n,m-1}+g_{n-1,m-1}$，边界为 $g_{1,m}=m+3$，$g_{i,i-1}=2$。注意加了 $2$ 后，原来为 $0$ 的位置会变成 $2$，因此我们新增了 $g_{i,i-1}$ 这个边界。

将 dp 转移放在平面直角坐标系的第一象限，等价于从某个边界出发，每次向上或向右上走一步，计算所有路径的权值和。下面分别考虑从两种不同边界出发的路径：

- 从边界 $(i,i-1)(i\ge 2)$ 出发的路径，我们要求第一步必须向上走到 $(i,i)$ 处。这样的路径权值均为 $2$，总贡献为 $\sum_{j=2}^n\binom{m-j}{n-j}\times 2=2\binom{m-1}{m-n+1}$。

- 从边界 $(1,i)(i\ge 1)$ 出发的路径，我们要求第一步必须向右上走到 $(2,i+1)$ 处。这样的路径权值为 $i+3$。总贡献为 $\sum_{j=1}^m\binom{m-j-1}{n-2}\times (j+3)$。

  注意到这里的求和由于带了一个乘积，是不好算的。因此我们考虑把每个乘积表示为另一种路线的种数。你发现若我们将起点设为 $(0,-3)$，每次要求往上或往右走一步，走到 $(1,i)$ 的方案数恰好为 $i+3$。因此，我们考虑将这部分计算为从 $(0,-3)$ 出发，走到 $(n,m)$ 的方案数，每条路径在首次离开第 $1$ 列时作分割，与原来的路径即可形成一一对应关系。

  需要注意的是，我们在走的过程中经过了 $(2,1),(2,0),(2,-1)$ 这三个点的路径是不合法的，需要减去。为了避免算重，我们只计数从右下方走到这三个点的路径，分别减去。最后可得出贡献为 $\binom{n+3}{n}-\binom{m+1}{n-2}-2\times \binom{m}{n-2}-3\times \binom{m-1}{n-2}$。

故 $g(n,m)$ 为 $2\binom{m-1}{m-n+1}+\binom{n+3}{n}-\binom{m+1}{n-2}-2\times \binom{m}{n-2}-3\times \binom{m-1}{n-2}$，$f$ 还要再减 $2$。预处理模数以下的阶乘并使用 Lucas 定理即可。

```cpp
#include<bits/stdc++.h>
#define rep(i,j,k) for(int i=j;i<=k;i++)
#define repp(i,j,k) for(int i=j;i>=k;i--)
#define pii pair<int,int>
#define mp make_pair
#define fir first
#define sec second
#define ls(x) (x<<1)
#define rs(x) ((x<<1)|1)
#define lowbit(i) (i&-i)
#define int long long
#define qingbai 666
using namespace std;
typedef long long ll;
const int N=2e7+2,mo=18888913;
const double PI=acos(-1);
void read(int &p){
    int x=0,w=1;
    char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')w=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<3)+(x<<1)+ch-'0';
        ch=getchar();
    }
    p=x*w;
}
int quick_power(int base,int x){
    int res=1;
    while(x){
        if(x&1)res*=base,res%=mo;
        base*=base,base%=mo;
        x>>=1;
    }
    return res;
}
int T,jc[N],qj[N];
int c(int x,int y){
    if(x<y)return 0;
    return jc[x]*qj[y]%mo*qj[x-y]%mo;
}
int lucas(int x,int y){
    if(x<mo&&y<mo)return c(x,y);
    return c(x%mo,y%mo)*lucas(x/mo,y/mo)%mo;
}
int solve(){
    int n,m;
    read(n),read(m);
    if(n==1)return m+1;
    if(n>m)return 0;
    int res=0;
    res=2*lucas(m-1,m-n+1)+lucas(m+3,n)-lucas(m+1,n-2)-2*lucas(m,n-2)-3*lucas(m-1,n-2)-2;
    res=(res%mo+mo)%mo;
    return res;
}
signed main(){
    jc[0]=qj[0]=1;
    rep(i,1,mo-1)
        jc[i]=jc[i-1]*i%mo;
    qj[mo-1]=quick_power(jc[mo-1],mo-2);
    repp(i,mo-2,1)
        qj[i]=qj[i+1]*(i+1)%mo;
    read(T);
    int ans=0;
    while(T--)
        ans^=solve();
    printf("%lld\n",ans);
    return 0;
}
```
