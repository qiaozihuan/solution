~~容斥好题。~~

因为不相邻这个条件太难维护了所以我们考虑强制钦定相邻后容斥。

这道题存在两道菜相邻的情况有两种：

1. 相邻的两个空位摆上两个相等的菜（A类）。
2. 原本就有的菜左右两边放上这道菜（B类）。

所以我们就会想到定义 $f_{i,j,k}$ 表示考虑到第 $i$ 个位置，钦定了 $j$ 个违反了A类，$k$ 个违反了B类。（令 $A$ 为两道菜都没指定位置的菜的种类数，$B$ 为只有一道菜没指定位置的菜的种类数）。

统计答案就是 $ans=\sum_{i=1}^{A}\sum_{j=1}^{B} (-1)^{i+j} f_{2 \times n,i,j} \times \frac{[2(A-i)+B-j]!}{2^{A-i}}$。
::::info[为什么要 $\times \frac{[2(A-i)+B-j]!}{2^{A-i}}$]
$2(A-i)+B-j$ 是剩下没钦定的菜的数量，让她们随便排列，因为A类的两道菜没区别所以要除去 $2^{A-i}$。
::::
考虑带着容斥系数用刷表法写转移：

要是 $i+1,i+2$ 的位置都是空位，就在剩下的 $A-j$ 种菜中选一种直接放上两道构成A类违规 $-1 \times (A-j)f_{i,j,k}  \to f_{i+2,j+1,k}$。

要是 $i+1,i+2$ 的位置有一个是空位，另一个是给定的菜，将这道菜放在空位上构成B类违规 $-1 \times f_{i,j,k}  \to f_{i+2,j,k+1}$。

注意上面的 $-1$ 是容斥系数。

然后我们就愉快的做完了，时间复杂度 $O(Tn^3)$。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define ll long long
#define FOR(i,a,b) for(int i=(a);i<=(int)b;i++)
#define ROF(i,a,b) for(int i=(b);i>=(int)a;i--)
const int N=102,inv2=500000004;
const int mod=1e9+7;
const double eps=1e-7;
using Vl=vector<int>;
using PI=array<ll,2>;
int n,n1,a[N<<1],f[N<<1][N][N],A,B,t[N],jc[N<<1],_[N<<1],ans;
inline void Add(int& x,int y){x+=y;x<mod||(x-=mod);}
inline void Del(int& x,int y){x-=y;x+=x>>31&mod;}
int main(){
//  freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
//  ios::sync_with_stdio(0);
//  cin.tie(0);cout.tie(0);
    int T;cin>>T;jc[0]=_[0]=1;
    for(int i=1;i<=200;i++) jc[i]=1ll*jc[i-1]*i%mod,_[i]=1ll*_[i-1]*inv2%mod;
    while(T--){
        FOR(i,1,n) t[i]=0;
        cin>>n;n1=n<<1;A=B=ans=0;
        FOR(i,1,n1) cin>>a[i],t[a[i]]++;
        FOR(i,1,n) A+=!t[i],B+=t[i]==1;
        f[0][0][0]=1;//f[i][j][k] 到第i个位置钦定有j个违反A限制，k个违反B限制方案数
        FOR(i,0,n1-1) FOR(j,0,A) FOR(k,0,B) if(f[i][j][k]){
            Add(f[i+1][j][k],f[i][j][k]);//不填
            if(i+2<=n1){
                if(!a[i+1]&&!a[i+2]) Del(f[i+2][j+1][k],1ll*f[i][j][k]*(A-j)%mod);//填两个一样的
                else if(!(a[i+1]&&a[i+2])&&t[max(a[i+1],a[i+2])]==1) Del(f[i+2][j][k+1],f[i][j][k]);//题目填的，再填一样的
            }
            f[i][j][k]=0;
        }
        FOR(i,0,A) FOR(j,0,B) Add(ans,1ll*f[n1][i][j]*jc[2*(A-i)+B-j]%mod*_[A-i]%mod),f[n1][i][j]=0;
        cout<<ans<<'\n';
    }
    return 0;
}
```

::::

upd on 2026.10.23：感谢[zhangxuanrui0422](https://www.luogu.com.cn/user/1135546)指出一处笔误。

upd on 2026.10.26：感谢[snowQAQ](https://www.luogu.com.cn/user/964469)再次指出一处笔误，对不起管理大大增加了你们的工作量。
