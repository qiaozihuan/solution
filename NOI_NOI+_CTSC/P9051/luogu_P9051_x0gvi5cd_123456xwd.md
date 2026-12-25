令 $x=\sum[a_i\le b_i]$，若 $x<k$，把 $a,b,k$ 翻转，以下认为 $x\ge k$。

若没有这个限制，设 $a_i=\min(a_i,b_i),b_i=\max(a_i,b_i)$，贪心的都选 $a$，得到最优方案，那么问题变为把 $k'=x-k$ 个位置从 $a_i$ 替换为 $b_i$，最小化最大子段和。

直接搞的话需要同时维护最大子段和和最大后缀和，非常不好考虑二分答案一个 $M$。

设 $f_{i,j}$ 表示确定了 $c_{1\sim i}$，且选了 $j$ 次 $b_i$，当前的最大后缀和，注意我们只能在原来就是 $a_i\le b_i$ 的位置上做交换。

转移为 $f_{i,j}=\max(0,\min(f_{i-1,j}+a_i,f_{i-1,j-1}+b_i))$。

若 $f_{i,j}>M$，则状态不合法。

设 $\Delta_{i,j}=f_{i,j}-f_{i,j-1}$，那么转移就是：$f_{i-1,j-1}+\min(\Delta_{i-1,j}+a_i,b_i)$。

由于我们是在最优方案上调整，$f_{i,*}$ 应该就是凸的，$\Delta_i$ 单调不降，证明一下：
$$
\begin{aligned}
\Delta_{i,j}&=f_{i-1,j-1}+\min(\Delta_{i-1,j}+a_i,b_i)-f_{i-1,j-2}-\min(\Delta_{i-1,j-1}+a_i,b_i)\\
&=\Delta_{i-1,j-1}+\min(\Delta_{i-1,j}+a_i,b_i)-\min(\Delta_{i-1,j-1}+a_i,b_i)\\
\end{aligned}
$$

1. 当 $\Delta_{i-1,j}+a_i\le b_i$，转移就是 $\Delta_{i,j}=\Delta_{i-1,j}$。
2. 当 $\Delta_{i-1,j-1}+a_i\le b_i,\Delta_{i-1,j}+a_i> b_i$，转移就是 $\Delta_{i,j}=b_i-a_i$。
3. 否则 $\Delta_{i,j}=\Delta_{i-1,j-1}$。

一开始显然是单调的，后面每次转移后单调性不变。

那么 $>M$ 的就是一段后缀，要对 $0$ 取 $\max$ 就是一段前缀，搞个 `set` 维护 $\Delta$ 顺带维护 $f_{i,0}=\sum_{j\le i}b_j$ 即可完成上述操作。

并且我们可以把 $<0$ 的那一段都缩起来，都看做是 $f_{i,0}$，因为这个前缀的最大后缀是 $< 0$ 的，那么以更后面结尾的子段和取到最大的时候肯定不会和这个前缀有关系。

最后如果图像中存在 $k$ 位置就是有解，否则无解。

如何构造方案？

由于 $\Delta$ 都是由一个可能被交换位置的 $a_i−b_i$ 贡献的，把最终没有由于 $>M$ 被弹出的位置记录下，这些位置，最后取 $k$ 个即可。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define int long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define fi first
#define se second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd
#define lowbit(x) (x&(-x))
#define ALL(x) (x).begin(),(x).end()
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=1e5+5,INF=0x3f3f3f3f;

int a[N],b[N],X,K,n,flag,can[N],ans[N];
vector<int> vec;set<pii> s;
bool check(int M){
    vec.clear();s.clear();
    int st=0,all=0;
    for(int i=1;i<=n;i++){
        st+=a[i];
        if(can[i]) s.insert(m_p(b[i]-a[i],i)),all+=b[i]-a[i];
        while(st+all>M){
            if(s.empty()) return 0;
            all-=(*s.rbegin()).fi;s.erase(prev(s.end()));
        }
        while(st<0){
            if(s.empty()){st=0;break;}
            if(st+(*s.begin()).fi<0){
                st+=(*s.begin()).fi,all-=(*s.begin()).fi;
                vec.p_b((*s.begin()).se);
                s.erase(*s.begin());
            }
            else{
                auto [w,p]=(*s.begin());
                s.erase(s.begin());all-=w;
                w+=st,st=0;s.insert(m_p(w,p));all+=w;
            }
        }
    }
    for(auto [w,p] : s) vec.p_b(p);
    return (vec.size()>=K);
}
signed main(){
    n=rd(),K=rd();
    for(int i=1;i<=n;i++)a[i]=rd();
    for(int i=1;i<=n;i++)b[i]=rd(),X+=(a[i]<=b[i]);
    if(X<K){
        K=n-K,flag=1,X=0;
        for(int i=1;i<=n;i++)swap(a[i],b[i]),X+=(a[i]<=b[i]);
    }
    K=X-K;
    for(int i=1;i<=n;i++){
        if(a[i]>b[i])swap(a[i],b[i]),can[i]=0;
        else can[i]=1;
    }
    int l=0,r=1e18,Ans=r;
    while(l<=r){
        if(check(mid)) Ans=mid,r=mid-1;
        else l=mid+1;
    }
    printf("%lld\n",Ans);check(Ans);
    for(int i=1;i<=n;i++) ans[i]=can[i]^1;
    while(vec.size()>K) vec.pop_back();
    for(auto i : vec) ans[i]=1;
    for(int i=1;i<=n;i++) putchar((ans[i]^flag)?'B':'A');
    return 0;
}
```
