[P16625 [GKS 2017 #D] Sherlock and Matrix Game](https://www.luogu.com.cn/problem/P16625)

:::info[题意]
给定长度为 $ n $ 的序列 $ a $ 和 $ b $，以及整数 $ k $，令 $ c_{i,j} = a_i \times b_j $，求 $ c $ 的所有非空子矩阵的和的第 $ k $ 大值。
:::

我们首先对题意进行一个转化：$ c $ 的子矩阵和相当于 $ a $ 的子段和乘 $ b $ 的子段和，因此所求即为 $ a $ 的子段和与 $ b $ 的子段和的乘积的第 $ k $ 大。

然而 $ a $ 和 $ b $ 的子段数量是 $ n ^ 2 $ 级别的，根本存不下。这时我们可以发现：**答案只会从前 $ k $ 大或前 $ k $ 小的子段和（有负数存在，负负得正）的乘积中产生**。

所以原问题被拆分成了两个子问题：

:::info[给定一个序列，求序列的前 $ k $ 大的子段和]
相当于求 $ sum_r - sum_l(1 \le r \le n, 0 \le l < r) $ 的前 $ k $ 大。对于同一个 $ r $，$ sum_l $ 越小，$ sum_r - sum_l $ 越大。

我们可以把四元组 $ (r,L,R,pos) $ （表示对于右端点 $ r $，$ [L,R] $ 中，左端点 $ pos $ 的 $ sum_{pos} $ 最小）扔进大根堆，键值为 $ sum_r - sum_{pos} $，每次取出堆顶，把 $ [L, R] $ 分裂成 $ [L, pos - 1] $ 和 $ [pos + 1，R] $，计算出新的 $ pos $ 后扔回堆中。$ pos $ 可以用 ST 表计算。
:::

::::info[给定两个序列，求两两乘积（两个序列中各取一个）的第 $ k $ 大值]
相当于求最小的 $ x $，满足 $ \ge x $ 的乘积个数 $ < k $，答案为 $ x - 1 $。可以二分。

:::info[如何计算 $ \ge x $ 的乘积个数？]
对于正整数序列，可以排序后双指针扫一遍，比较容易。

对于负数的处理，需要取绝对值并把不等号方向取反。

对于 $ 0 $ 可能需要单独考虑。

笔者的代码中将序列分为了正数，$ 0 $，负数（存的是绝对值）三部分，进行分讨。
:::
::::

单组数据时间复杂度 $ O((n + k) \log k + k \log V) $，其中 $ V $ 是二分的值域。

具体实现细节比较多，可以看代码。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+10;
int T,n,k,a[N],b[N],C,D,E1,E2,F,r[N],s[N],lg[N],f[N][20];
ll suma[N],sumb[N],cnt1,cnt2;//cnt:0 的个数
vector<ll>P1,N1,P2,N2;//P:正数 N:负数
struct MIN{
    int x,l,r;ll Min;
    friend bool operator < (const MIN &x,const MIN &y){return x.Min>y.Min;}
};
struct MAX{
    int x,l,r;ll Max;
    friend bool operator < (const MAX &x,const MAX &y){return x.Max<y.Max;}
};
int get_min(ll *sum,int x,int y){
    if(sum[x]<=sum[y])return x;
    return y;
}
int get_max(ll *sum,int x,int y){
    if(sum[x]>=sum[y])return x;
    return y;
}
int query_min(ll *sum,int l,int r){
    int k=lg[r-l+1];
    return get_min(sum,f[l][k],f[r-(1<<k)+1][k]);
}
int query_max(ll *sum,int l,int r){
    int k=lg[r-l+1];
    return get_max(sum,f[l][k],f[r-(1<<k)+1][k]);
}
ll count(ll lim){
    ll res=0;
    if(lim<=0)res+=cnt1*(P2.size()+N2.size())+cnt2*(P1.size()+N1.size())+cnt1*cnt2;//0 的处理
    if(P2.size()){//正*正
        for(int i=0,j=P2.size()-1;i<P1.size();i++){
            while(j>0&&P1[i]*P2[j-1]>=lim)j--;
            if(P1[i]*P2[j]>=lim)res+=P2.size()-j;
        }
    }
    if(N2.size()){//负*负
        for(int i=0,j=N2.size()-1;i<N1.size();i++){
            while(j>0&&N1[i]*N2[j-1]>=lim)j--;
            if(N1[i]*N2[j]>=lim)res+=N2.size()-j;
        }
    }
    lim=-lim;
    if(N2.size()){//正*负
        for(int i=0,j=N2.size()-1;i<P1.size();i++){
            while(j>0&&P1[i]*N2[j]>lim)j--;
            if(P1[i]*N2[j]<=lim)res+=j+1;
        }
    }
    if(P2.size()){//负*正
        for(int i=0,j=P2.size()-1;i<N1.size();i++){
            while(j>0&&N1[i]*P2[j]>lim)j--;
            if(N1[i]*P2[j]<=lim)res+=j+1;
        }
    }
    return res;
}
void solve(ll *sum,vector<ll>&P,vector<ll>&N,ll &cnt){
    ll lim=1ll*(n+1)*n/2;
    for(int i=0;i<n;i++)f[i][0]=i;
    for(int j=1;j<=lg[n];j++)
        for(int i=0;i+(1<<j)-1<n;i++)f[i][j]=get_min(sum,f[i][j-1],f[i+(1<<j-1)][j-1]);
    priority_queue<MAX>qmax;
    for(int i=1;i<=n;i++)qmax.push(MAX{i,0,i-1,sum[i]-sum[query_min(sum,0,i-1)]});
    for(int i=1;i<=min(1ll*k,lim/2);i++){//当 n 比较小时，前 k 大可能会与前 k 小重复
        MAX cur=qmax.top();qmax.pop();
        if(cur.Max>0)P.push_back(cur.Max);
        else if(cur.Max<0)N.push_back(-cur.Max);
        else cnt++;
        int pos=query_min(sum,cur.l,cur.r);
        if(cur.l<pos)qmax.push(MAX{cur.x,cur.l,pos-1,sum[cur.x]-sum[query_min(sum,cur.l,pos-1)]});
        if(pos<cur.r)qmax.push(MAX{cur.x,pos+1,cur.r,sum[cur.x]-sum[query_min(sum,pos+1,cur.r)]});
    }
    for(int i=0;i<n;i++)f[i][0]=i;
    for(int j=1;j<=lg[n];j++)
        for(int i=0;i+(1<<j)-1<n;i++)f[i][j]=get_max(sum,f[i][j-1],f[i+(1<<j-1)][j-1]);
    priority_queue<MIN>qmin;
    for(int i=1;i<=n;i++)qmin.push(MIN{i,0,i-1,sum[i]-sum[query_max(sum,0,i-1)]});
    for(int i=1;i<=min(1ll*k,(lim+1)/2);i++){
        MIN cur=qmin.top();qmin.pop();
        if(cur.Min>0)P.push_back(cur.Min);
        else if(cur.Min<0)N.push_back(-cur.Min);
        else cnt++;
        int pos=query_max(sum,cur.l,cur.r);
        if(cur.l<pos)qmin.push(MIN{cur.x,cur.l,pos-1,sum[cur.x]-sum[query_max(sum,cur.l,pos-1)]});
        if(pos<cur.r)qmin.push(MIN{cur.x,pos+1,cur.r,sum[cur.x]-sum[query_max(sum,pos+1,cur.r)]});
    }
}
int main(){
    cin.tie(0)->sync_with_stdio(0);
    cin>>T;
    lg[0]=-1;
    for(int i=1;i<=100001;i++)lg[i]=lg[i>>1]+1;
    for(int _=1;_<=T;_++){
        cout<<"Case #"<<_<<": ";
        cin>>n>>k>>a[1]>>b[1]>>C>>D>>E1>>E2>>F;
        r[1]=s[1]=0;
        for(int i=2;i<=n;i++){
            a[i]=(C*a[i-1]+D*b[i-1]+E1)%F;
            b[i]=(D*a[i-1]+C*b[i-1]+E2)%F;
            r[i]=(C*r[i-1]+D*s[i-1]+E1)%2;
            s[i]=(D*r[i-1]+C*s[i-1]+E2)%2;
        }
        for(int i=2;i<=n;i++){
            if(r[i]&1)a[i]=-a[i];
            if(s[i]&1)b[i]=-b[i];
        }
        for(int i=1;i<=n;i++)suma[i]=suma[i-1]+a[i],sumb[i]=sumb[i-1]+b[i];
        N1.clear();P1.clear();N2.clear();P2.clear();
        cnt1=cnt2=0;
        solve(suma,P1,N1,cnt1);
        solve(sumb,P2,N2,cnt2);
        sort(N1.begin(),N1.end());sort(P1.begin(),P1.end());
        sort(N2.begin(),N2.end());sort(P2.begin(),P2.end());
        ll l=-1e15,r=1e15,mid,ans;
        while(l<=r){
            mid=l+r>>1;
            if(count(mid)<k){
                ans=mid;
                r=mid-1;
            }
            else l=mid+1;
        }
        cout<<ans-1<<'\n';
    }
    return 0;
} 
```
:::
