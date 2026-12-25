首先 $R_i \gets R_i - 1$ 变为选段，然后离散化端点。

看到字典序，直接按位贪心，每次考虑选入一个区间，找到其所在空白段的做右端点，讲空白段贡献删掉将区间自己与新增的两个空白段贡献加上判断是否大于等于 $k$ 即可。

问题变为判断空白段贡献，暴力的话存在一个 $O(n)$ 的 dp 做法，设计状态 $dp_i$ 表示从 $i$ 出发到终点最多可以拼接多少段，有 $dp_{i} = dp_{i+1},dp_{L_i} = dp_{R_i+1} + 1$。

快速计算下空白段贡献可以考虑倍增跳，我们设计状态 $dp_{i,j}$ 表示从 $i$ 出发跳 $2^j$ 步最靠前能到哪，有 $dp_{0,i} = dp_{0,i+1},dp_{0,L_i} = R_i,dp_{i,j} = dp_{dp_{i,j-1}+1,j-1}$，直接 $O(n \log n)$ 预处理即可。

每次跳空白段就从二进制高位向低位枚举跳，单次也是 $O(n)$。

维护空白段可以用 set 维护端点并给覆盖的段打上标记完成，总时间复杂度 $O(n \log n)$。


```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 2e5+114;
int jump[maxn][20];//jump[i][j] i 2^j
int b[maxn],P[maxn],tot;
int vis[maxn];
int n,k;
int L[maxn],R[maxn];
set<int> S;
int ask(int l,int r){
    if(l>r) return 0;
    int res=0;
    int u=l;
    for(int i=19;i>=0;i--){
        if(jump[u][i]<=r){
            u=jump[u][i]+1;
            res+=(1<<i);
        }
    }
    return res;
}
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n>>k;
    for(int i=1;i<=n;i++){
        cin>>L[i]>>R[i];
        R[i]--;
        b[i*2-1]=L[i];
        b[i*2]=R[i];
    }
    sort(b+1,b+2*n+1);
    for(int i=1;i<=2*n;i++){
        if(b[i]!=b[i-1]) P[++tot]=b[i];
    }
    memset(jump,0x3f3f3f3f,sizeof(jump));
    for(int i=1;i<=n;i++){
        int l=1,r=tot+1;
        while(l+1<r){
            int mid=(l+r)>>1;
            if(L[i]>=P[mid]) l=mid;
            else r=mid;
        }
        L[i]=l;
        l=1,r=tot+1;
        while(l+1<r){
            int mid=(l+r)>>1;
            if(R[i]>=P[mid]) l=mid;
            else r=mid;
        }
        R[i]=l;
        jump[L[i]][0]=min(jump[L[i]][0],R[i]);
    }
    for(int i=tot;i>=1;i--) jump[i][0]=min(jump[i][0],jump[i+1][0]);
    for(int i=1;i<20;i++){
        for(int j=1;j<=tot;j++) 
            if(jump[j][i-1]+1<=tot)
                jump[j][i]=min(jump[j][i],jump[jump[j][i-1]+1][i-1]);
    }
    S.insert(0);
    S.insert(tot+1);
    int ans=ask(1,tot);
    if(ans<k){
        cout<<"-1\n";
        return 0;
    }
    vector<int> vec;
    for(int i=1;i<=n;i++){
        if(vis[L[i]]==0&&vis[R[i]]==0&&(*S.lower_bound(L[i]))>R[i]){
            auto it=S.lower_bound(L[i]);
            int rt=(*it);
            it--;
            int lt=(*it);
            lt++,rt--;
            if(ans-ask(lt,rt)+ask(lt,L[i]-1)+ask(R[i]+1,rt)+1>=k){
                ans=ans-ask(lt,rt)+ask(lt,L[i]-1)+ask(R[i]+1,rt)+1;
                vec.push_back(i);
                for(int j=L[i];j<=R[i];j++) vis[j]=1;
                S.insert(L[i]);
                S.insert(R[i]);
                if(vec.size()==k) break;
            }
        }
    }
    for(int x:vec) cout<<x<<'\n';
    return 0;
}
```
