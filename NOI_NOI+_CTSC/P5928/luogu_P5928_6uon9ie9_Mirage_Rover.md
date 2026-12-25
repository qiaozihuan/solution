Rain_chr 大神说得对，但是我不会半平面交，所以我模拟退火。

## 思路

我们显然可以对于每种批量阅读预处理出它们分别能读完的书，显然可以用一个 bitset 来存储。

然后我们考虑模拟退火，定义目标函数：

$$
f(S)=
\begin{cases}
\displaystyle\sum_{i=1}^{n} [i\in S]\cdot w_i,
& \displaystyle\bigvee_{i\in S} cover_i = (1\ll p)-1,\\[6pt]
+\infty,
& \text{otherwise}.
\end{cases}
$$

其中 $S$ 表示当前选取的批量阅读集合，$cover_i$ 表示第 $i$ 种阅读方案能读完的书籍集合。我们显然需要最小化 $f(S)$.

我们每次扰动考虑随机选取一种批量阅读，将其反转，即若其原先在集合 $S$ 中，则移出集合，否则加入集合。

然后就是漫长的调参了，不想调参的也可以直接用我的参数。

## Code

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=110,inf=1e9+7;
int n,p,ans;
int a[N],b[N],c[N],w[N],x[N],y[N];
bool cs[N],best[N];
bitset<N> cover[N];
mt19937 s(time(NULL));
int calc(){
    bitset<N> mask;
    int res=0;
    for(int i=1;i<=n;i++){
        if(!cs[i]) continue;
        mask|=cover[i];
        res+=w[i];
    }
    if(mask.count()==p) return res;
    return inf;
}
void SA(){
    double T=2333.0,dT=0.9996;
    if(s()%2==0) for(int i=1;i<=n;i++) cs[i]=best[i];
    else for(int i=1;i<=n;i++) cs[i]=s()%2;
    int cur=calc();
    if(cur<ans){
        ans=cur;
        for(int i=1;i<=n;i++) best[i]=cs[i];
    }
    while(T>1e-3){
        int nx=s()%n+1;
        cs[nx]^=1;
        int nv=calc(),dE=nv-cur;
        if(dE<0||exp((double)-dE/T)>(double)s()/(double)s.max()){
            cur=nv;
            if(cur<ans){
                ans=cur;
                for(int i=1;i<=n;i++) best[i]=cs[i];
            }
        }
        else cs[nx]^=1;
        T*=dT;
    }
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>n>>p;
    for(int i=1;i<=n;i++){
        cin>>a[i]>>b[i]>>c[i]>>w[i];
        cs[i]=1;
        best[i]=1;
    }
    for(int i=1;i<=p;i++){
        cin>>x[i]>>y[i];
        for(int j=1;j<=n;j++) if(a[j]*x[i]+b[j]*y[i]<=c[j]) cover[j][i]=1;
    }
    ans=calc();
    while((double)clock()/CLOCKS_PER_SEC<=0.98) SA();
    cout<<(ans==inf?-1:ans);
    return 0;
}
```
