一个比较暴力的分治做法。

先考虑全局询问，那么不论如何划分，每个子区间的相同 $\operatorname{mex}$ 一定就是全局 $\operatorname{mex}$，那么就是问全局最多可以划分为多少个 $\operatorname{mex}$ 一样的段，合并两个段后一定依然正确。

如何搞呢？贪心的从前往后枚举即可，一满足条件就换一段，肯定是最优的。

但现在有多个询问，怎么搞？发现一个性质，就是你同时从前往后和从后往前枚举可以达到相同的效果。

首先还是求出这个询问区间内对应的 $\operatorname{mex}$，具体来说可以固定左端点，求接出对于右端点，此时 $\operatorname{mex}$ 值，显然是一个递增序列，每次左端点加一的时候，对 $[l+1,nxt_{a_l})$ 区间内的 $\operatorname{mex}$ 有影响，大致是一个区间取 $\min$ 操作，ODT 一下即可。

然后对于当前的分治区间，处理出左边所有节点到 $mid$，右边所有节点到 $mid$ 进行贪心匹配最终匹配到的区间端点（可以进行多轮匹配）及其匹配到的区间个数 $L_i,R_i,suml_i,sumr_i$ 然后大概答案就是 $suml_x+sumr_y+[\operatorname{mex}(L_x+1,R_y-1)==\operatorname{mex}(x,y)]$ 

注意一下 $[x,mid],[mid+1,y]$ 的整体 $\operatorname{mex}$ 和询问的区间 $\operatorname{mex}$ 不一样的情况。

每一层的这些信息都可以用 set + dp求出，时间为 $\mathcal{O}(n\log n)$。

总时间为 $\mathcal{O}(n\log^2 n)$。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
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
const int N=6e5+5,INF=0x3f3f3f3f;

int n,q,ans[N],Mex[N],a[N],cnt[N],m,nxt[N],L[N],suml[N],R[N],sumr[N],las[N],tmp[N];
vector<pii> A[N],B[N];
set<int> mex;
void solve(int l,int r){
    if(l==r){
        while(!A[l].empty()) ans[A[l].back().se]=1,A[l].pop_back();
        return;
    }
    for(int i=l;i<=mid;i++)las[a[i]]=0;
    for(int i=mid;i>=l;i--) nxt[i]=las[a[i]],las[a[i]]=i;
    suml[mid+1]=0,Mex[mid+1]=1,L[mid+1]=mid;
    for(int res=1,i=mid;i>=l;i--){
        cnt[a[i]]++;
        while(cnt[res]) res++;
        Mex[i]=res;
    }
    for(int i=l;i<=mid;i++) cnt[a[i]]=0;
    for(int i=mid,res=1;i>=l;i--){
        if(Mex[i]!=Mex[i+1]){//值域肯定变化
            cnt[a[i]]=i;
            while(res<Mex[i]) mex.insert(cnt[res]),res++;
        }
        else{
            if(a[i]<res) mex.erase(cnt[a[i]]),mex.insert(i);
            cnt[a[i]]=i;
        }
        int j=(mex.empty()?i:*mex.rbegin());
        L[i]=(Mex[j+1]==Mex[i])?L[j+1]:j,suml[i]=suml[j+1]*(Mex[j+1]==Mex[i])+1;
    }
    mex.clear();for(int i=l;i<=mid;i++) cnt[a[i]]=0;

    for(int i=mid+1;i<=r;i++)las[a[i]]=0;
    for(int i=mid+1;i<=r;i++) nxt[i]=las[a[i]],las[a[i]]=i;
    sumr[mid]=0,Mex[mid]=1,R[mid]=mid+1;
    for(int res=1,i=mid+1;i<=r;i++){
        cnt[a[i]]++;
        while(cnt[res]) res++;
        Mex[i]=res;
    }
    for(int i=mid+1;i<=r;i++) cnt[a[i]]=0;
    for(int i=mid+1,res=1;i<=r;i++){
        if(Mex[i]!=Mex[i-1]){//值域肯定变化
            cnt[a[i]]=i;
            while(res<Mex[i]) mex.insert(cnt[res]),res++;
        }
        else{
            if(a[i]<res) mex.erase(cnt[a[i]]),mex.insert(i);
            cnt[a[i]]=i;
        }
        int j=(mex.empty()?i:*mex.begin());
        R[i]=(Mex[j-1]==Mex[i])?R[j-1]:j,sumr[i]=sumr[j-1]*(Mex[j-1]==Mex[i])+1;
    }
    mex.clear();for(int i=mid+1;i<=r;i++) cnt[a[i]]=0;

    for(int i=l;i<=mid;i++){
        while(!A[i].empty()&&A[i].back().fi>mid){
            auto [j,id]=A[i].back();A[i].pop_back();
            ans[id]+=suml[i]*(Mex[i]==tmp[id])+sumr[j]*(Mex[j]==tmp[id]);
            int x=(Mex[i]==tmp[id])?L[i]+1:i,y=(Mex[j]==tmp[id])?R[j]-1:j;
            if(x<=y) B[x].p_b(m_p(y,id));
        }
    }
    solve(l,mid),solve(mid+1,r);
}
struct node{
    mutable int l,r,w;
    friend bool operator<(const node &x,const node &y){return x.l<y.l;}
};
set<node> s;
set<node>::iterator split(int i){
    auto it=prev(s.upper_bound({i,INF,INF}));
    if((*it).r==i) return it;
    int l1=(*it).l,r1=i,l2=i+1,r2=(*it).r,w=(*it).w;
    s.erase(it);s.insert({l2,r2,w});return s.insert({l1,r1,w}).fi;
}
std::vector<int> solve(int _n, std::vector<int>& v,int _q, std::vector<std::pair<int, int>>& queries){
    n=_n,q=_q;
    for(int i=1;i<=n;i++)a[i]=v[i-1],m=max(m,a[i]);
    for(int i=1;i<=q;i++){
        auto [l,r]=queries[i-1];
        A[l+1].p_b(m_p(r+1,i));
    }
    for(int i=1;i<=n;i++)sort(A[i].begin(),A[i].end());
    for(int i=1,now=1;i<=n;i++){
        cnt[a[i]]++;
        while(cnt[now]) now++;
        s.insert({i,i,now});
    }
    for(int i=1;i<=m;i++)cnt[i]=n+1;
    for(int i=n;i;i--) nxt[i]=cnt[a[i]],cnt[a[i]]=i;
    for(int i=1;i<=n;i++){
        for(auto [r,id] : A[i]){
            auto it=prev(s.upper_bound({r,INF,INF}));
            tmp[id]=(*it).w;
        }
        int y=nxt[i]-1,x;
        (*s.begin()).l++;if((*s.begin()).l>(*s.begin()).r) s.erase(s.begin());
        if(y==i)continue;
        auto it=split(y),iter=it;
        if((*it).w<=a[i])continue;
        while(iter!=s.begin()&&(*prev(iter)).w>=a[i])iter=prev(iter);
        x=(*iter).l,it=next(it);
        s.erase(iter,it);s.insert({x,y,a[i]});
    }
    memset(cnt,0,sizeof(cnt));
    solve(1,n);
    memset(cnt,0,sizeof(cnt));s.clear();
    for(int i=1,now=1;i<=n;i++){
        cnt[a[i]]++;
        while(cnt[now]) now++;
        s.insert({i,i,now});
    }
    for(int i=1;i<=m;i++)cnt[i]=n+1;
    for(int i=n;i;i--) nxt[i]=cnt[a[i]],cnt[a[i]]=i;
    for(int i=1;i<=n;i++){
        for(auto [r,id] : B[i]){
            auto it=prev(s.upper_bound({r,INF,INF}));
            ans[id]+=((*it).w==tmp[id]);
        }
        int y=nxt[i]-1,x;
        (*s.begin()).l++;if((*s.begin()).l>(*s.begin()).r) s.erase(s.begin());
        if(y==i)continue;
        auto it=split(y),iter=it;
        if((*it).w<=a[i])continue;
        while(iter!=s.begin()&&(*prev(iter)).w>=a[i])iter=prev(iter);
        x=(*iter).l,it=next(it);
        s.erase(iter,it);s.insert({x,y,a[i]});
    }
    vector<int> Ans;
    for(int i=1;i<=q;i++)Ans.p_b(ans[i]);
    return Ans;
}
