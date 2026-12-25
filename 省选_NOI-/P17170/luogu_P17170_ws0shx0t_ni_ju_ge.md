场上口胡出来了。

## 思路
首先容易转化成确定长度分别为 $n,m$ 的序列 $p,q$ 使得 $a_{i,j}=p_i\oplus q_j$。那么合法的 $A$ 就应有 $a_{i,j}\oplus a_{i,1}\oplus a_{i,j}\oplus a_{1,1}=0$ 了（把 $p_i\oplus q_j$ 带进去就相互抵消了）。

然后不难发现确定 $p_1$ 之后，$p,q$ 每一项的值都被确定下来了。具体地，若 $p_1=t$，则 $q_i=a_{1,i}\oplus t,p_i=a_{i,1}\oplus q_1=a_{1,1}\oplus a_{i,1}\oplus t$。于是考虑枚举 $p_1$，然后计算总代价。

接下来要解决的问题是想要用最少的 $0\le x\le L$ 凑出 $k$，那么至少要多少个 $x$，不可行时为 $+\infty$。设这个值为 $f(k,L)$，则总代价即为

$$g(p_1)=\sum_{i=1}^n f(p_i,R_i)+\sum_{i=1}^m f(q_i,C_i)=\sum_{i=1}^n f(a_{1,1}\oplus a_{i,1}\oplus p_1,R_i)+\sum_{i=1}^m f(a_{1,i}\oplus p_1,C_i)$$

容易观察到 $f(k,L)$ 只有 $4$ 种取值：$0,1,2,+\infty$。这是因为当 $k=0$ 时，显然不需要 $x$；当 $0<k\le L$ 时，一个 $x$ 足够；若 $L<k\le H(L)$，则令 $x_1=\frac{H(L)}{2},x_2=k\oplus x_1$ 即可（这里 $H(i)$ 指最小的满足 $i<2^p$ 且 $p$ 为整数的 $2^p$）；否则由于 $k$ 的最高位已经超出了 $L$ 的最高位，所以不可能用 $\le L$ 的数异或得到。到这里可以做到 $O(nm+V(n+m))$。

接下来，发现对于固定的 $b,L$，$t\oplus b$ 和 $L$ 的大小关系随 $t$ 的增长只会发生 $O(\log V)$ 次变化。这是因为若 $t\oplus b>L$，则定有一个高位使得 $L$ 的这一位为 $0$，且 $t\oplus b$ 的这一位为 $1$，且更高的位相等。此时，更低的位 $t$ 可以随意取值，于是此时可行的 $t$ 是一段连续的区间。由于只有 $O(\log V)$ 个位，所以只会形成 $O(\log V)$ 个区间，那么变化次数显然就是 $O(\log V)$ 的了。而 $f(k\oplus p_1,L)$ 的取值只和 $0,L,H(L)$ 与 $k\oplus p_1$ 的大小关系相关，所以变化点个数同样也是 $O(\log V)$ 的。由于 $g(p_1)$ 由 $n+m$ 个这样的函数组成，所以变化点个数是 $O((n+m)\log V)$ 的，因此预处理出这些变化点及其带来的变化，从小到大更新答案即可。

复杂度 $O(nm+(n+m)\log V\log((n+m)\log V))$。
## 代码
有点卡常啊。
```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
#define ri register int
#define ld long double
#define stg string
#define Cn const
using namespace std;
inline int read() {
    int r=0,flag=1;char c = getchar();
    while(c<'0'||c>'9') {if(c=='-') flag=-1;c=getchar();}
    while(c<='9'&&c>='0') {r=(r<<1)+(r<<3)+(c-'0');c=getchar();}
    return r*flag;
}
const int N=5e4+5,LOG=30;
inline int H(int x) {
    int l=0,r=LOG,mid,res=0;
    while(l<=r) {
        mid=(l+r)/2;
        if(x<(1<<mid)) r=mid-1,res=mid;
        else l=mid+1;
    }
    return (1<<res)-1;
}
vector<pair<int,int> > v;
inline void add(int b,int L,int fl) {
    if(L==0) {
        v.push_back(make_pair(0,fl));
        v.push_back(make_pair(b,-fl));
        v.push_back(make_pair(b+1,fl));
        return;
    }
    int nw=0;
    for(int i=LOG-1;i>=0;i--) {
        int c1=(b&(1<<i)),c2=(L&(1<<i));
        if(!c2) {
            v.push_back(make_pair(nw+(c1^(1<<i)),fl));
            if(nw+(c1^(1<<i))+(1<<i)!=(1<<LOG)) v.push_back(make_pair(nw+(c1^(1<<i))+(1<<i),-fl));
        }
        nw=(nw^(c1^c2));
    }
}
int n,m,R[N],C[N],T;
int main() {
    T=read();
    while(T--) {
        v.clear();
        n=read();m=read();
        for(int i=1;i<=n;i++) R[i]=read();
        for(int i=1;i<=m;i++) C[i]=read();
        int a[n+5][m+5];
        for(int i=1;i<=n;i++) {
            for(int j=1;j<=m;j++) a[i][j]=read();
        }
        bool fl=0;int t=a[1][1];
        for(int i=1;i<=n;i++) {
            for(int j=1;j<=m;j++) {
                if((a[i][j]^t^a[i][1]^a[1][j])!=0) {
                    fl=1;
                    break;
                }
            }
            if(fl) break;
        }
        if(fl) {
            cout<<-1<<'\n';
            continue;
        }
        for(int i=1;i<=n;i++) {
            add(t^a[i][1],0,1);
            add(t^a[i][1],R[i],1);
            add(t^a[i][1],H(R[i]),4*N);
        }
        for(int i=1;i<=m;i++) {
            add(a[1][i],0,1);
            add(a[1][i],C[i],1);
            add(a[1][i],H(C[i]),4*N);
        }
        v.push_back(make_pair((1<<30)+1,0));
        sort(v.begin(),v.end());
        int mn=4*N;ll cnt=0,lst=0;
        for(int i=0;i<v.size();i++) {
            //cout<<v[i].first<<" "<<v[i].second<<" "<<cnt<<endl;
            if(v[i].first!=lst) {
                mn=min(mn*1ll,cnt);
                lst=v[i].first;
            }
            cnt=cnt+v[i].second;
        }
        if(mn==4*N) cout<<-1<<'\n';
        else cout<<mn<<'\n';
    }
}
```
