# 分析“划分”
观察样例，注意到最优的分组方式：
1. 所有 $0$ 和任意的非 $0$ 数合为一组（若有非 $0$ 数，可以忽略所有 $0$）
2. 将区间内每个 $1$ 与尽量小的偶数成对分组
3. 其余单个成组
 
::::info[证明]
第一条显然。\
对于整数 $x$，若 $x \oplus 1 > x$，即 $x$ 为偶数，则 $x$ 和 $1$ 可以合成一组，并且会使“价值”乘上 $\frac{x+1}{x}=1+\frac{1}{x}$，因而 $x$ 越小越好。\
我们注意到，对于整数 $a,b \geq 2$，有 $a \oplus b \le a+b \le a \times b$，所以大于等于 $2$ 的数在同一组是不优的。

::::

# 求解
## 流程
对于区间 $[l,r]$：
1. 特判全 $0$
2. 先求出非零数的乘积 $s$（前缀和 + 逆元）
3. 将其中偶数排序，得到 $b$ 数组，设区间内有 $k$ 个 $1$，对于每个 $1 \le i \le \min(k,|b|)$ 的 $b_i$，$s \leftarrow s \times \frac{b_i+1}{b_i}$

答案即为 $s$。\
时间复杂度 $O(nq \log n)$，于是我们获得 $40$ 分。

## 优化

我们考虑优化步骤三，这相当于区间内求前 $k$ 小的数对应权值的积，竟然疑似是[主席树](https://oi-wiki.org/ds/persistent-seg/)！不同的是，第 $k$ 小的可能有多个，需要特殊处理，可参见代码。\
时间复杂度 $O((n+q) \log n)$。

## ~~恶心的~~特判

交上去竟然是 $55$ 分？！~~出题人不能让你快快乐乐切 T3。~~ 注意到：可能有：$a_{i} = P$ 或 $a_{i}+1=P$。这是个人的一些处理，可能有更方便的，敬请指出：
1. $a_{i}=P$：因为 $P$ 是奇数，所以它会自成一组，区间内如果出现 $P$，直接输出 `0`。
2. $a_{i}+1=P$：主席树中存的权值是 $\frac{a_i+1}{a_i}$ 的积，这样会在主席树做差分的时候出现严重问题，于是我们索性在此时令加入的权值为 $1$（也就是不造成影响），再判区间内有没有 $P-1$ 并且会不会和 $1$ 合并。

（这部分口述略有混乱，不明白请看代码）

# AC 代码
细节敬请观赏代码。
```cpp
#include<bits/stdc++.h>
#define debug cerr<<"  \033[1;31;40m"<<__LINE__<<"\033[0m\t"
#define ll long long
#define pii pair<int,int>
using namespace std;

const int N=5e5+5,P=998244353,M=(1<<30)+5;

int a[N];
int pre1[N],pre0[N];
int mul[N];
unordered_map<int,int> delt;// 存，(x+1)/x，省一个逆元的 log

int qpow(int x,ll y){
    int res=1;
    while(y){
        if(y&1)res=1LL*res*x%P;
        y>>=1;
        x=1LL*x*x%P;
    }
    return res;
}

int iv(int num){
    return qpow(num,P-2);
}

struct Node{
    int ls,rs;
    int L,R;
    int sum=1;//区间内 权值 (x+1)/x 的积
    int cnt=0;//区间内有多少个数
}tr[N<<5];

int root[N];
int tot=0;

int newNode(int l,int r){
    tot++;
    tr[tot].L=l,tr[tot].R=r;
    return tot;
}

void modify(int pre,int now,int x,int de){
    tr[now].sum=1LL*tr[pre].sum*de%P;
    tr[now].cnt=tr[pre].cnt+1;
    if(tr[now].L==tr[now].R){
        return;
    }
    int mid=tr[now].L+tr[now].R>>1;
    if(x<=mid){
        if(tr[now].ls==0)tr[now].ls=newNode(tr[now].L,mid);
        tr[now].rs=tr[pre].rs;
        modify(tr[pre].ls,tr[now].ls,x,de);
    }else{
        if(tr[now].rs==0)tr[now].rs=newNode(mid+1,tr[now].R);
        tr[now].ls=tr[pre].ls;
        modify(tr[pre].rs,tr[now].rs,x,de);
    }
}

pii operator+(const pii &A,const pii &B){
    return {1LL*A.first*B.first%P,A.second+B.second};
}

pii query(int now,int L,int R){//存有多少个，与乘积
    if(now==0)return {1,0};
    if(L<=tr[now].L && tr[now].R<=R){
        return {tr[now].sum,tr[now].cnt};
    }
    int mid=tr[now].L+tr[now].R>>1;
    pii sum={1,0};
    if(L<=mid)sum=sum+query(tr[now].ls,L,R);
    if(R>mid)sum=sum+query(tr[now].rs,L,R);
    return sum;
}

int getNum(int now,int pre,int k){//第k小的
    if(tr[now].L==tr[now].R){
        return tr[now].L;
    }
    int mid=tr[now].L+tr[now].R>>1;
    int cntL=tr[tr[now].ls].cnt-tr[tr[pre].ls].cnt;
    if(k<=cntL)return getNum(tr[now].ls,tr[pre].ls,k);
    else return getNum(tr[now].rs,tr[pre].rs,k-cntL);
}
int pre352[N],pre353[N];//特判 P-1,P

int calc(int l,int r,int lim){//前lim小的偶数
    lim=min(lim,tr[root[r]].cnt-tr[root[l-1]].cnt);
    if(lim==0)return 1;
    int k=getNum(root[r],root[l-1],lim);//k是最后一个满足条件的数（<=k-1直接query，k单算）
    if(k>=P-1 && pre352[r]!=pre352[l-1])return 0;//区间里面有P-1 且会和1合并
    auto [sum1,cnt1]=query(root[r],1,k-1);
    auto [sum2,cnt2]=query(root[l-1],1,k-1);
    assert(lim-cnt1+cnt2>0);
    int ans=1LL*sum1*iv(sum2)%P*qpow(delt[k],lim-(cnt1-cnt2))%P;
    return ans;
}

int n,q;


int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>n>>q;
    mul[0]=1;
    root[0]=newNode(0,M);
    for(int i=1;i<=n;i++){
        cin>>a[i];
        pre352[i]=pre352[i-1]+(a[i]==P-1);
        pre353[i]=pre353[i-1]+(a[i]==P);
        pre1[i]=pre1[i-1]+(a[i]==1);
        pre0[i]=pre0[i-1]+(a[i]==0);
        mul[i]=1LL*mul[i-1]*max(1,a[i]%P)%P;//a[i]%P==0时忽略 
        root[i]=root[i-1];
        if((a[i]&1) || a[i]==0)continue;//可以和1成一组
        delt[a[i]]=1LL*(a[i]+1)*iv(a[i])%P;//对总答案的影响
        root[i]=newNode(0,M);
        modify(root[i-1],root[i],a[i],max(1,delt[a[i]]));//和1取max，以免出现0，导致差分出现问题
    }
    while(q--){
        int l,r;cin>>l>>r;
        int cnt1=pre1[r]-pre1[l-1],cnt0=pre0[r]-pre0[l-1];
        if(cnt0==r-l+1 || pre353[r]!=pre353[l-1]){//全0或有P
            cout<<0<<'\n';
            continue;
        }
        int ans=1LL*mul[r]*iv(mul[l-1])%P*calc(l,r,cnt1)%P;
        cout<<ans<<'\n';
    }
    return 0;
}
```
第一次进前十，发题解纪念一下。\
如有错误敬请指出。
