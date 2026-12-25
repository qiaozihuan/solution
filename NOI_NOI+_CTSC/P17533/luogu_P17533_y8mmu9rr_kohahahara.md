[[JAG 2026 Summer Camp #1] Longest Symmetry](https://www.luogu.com.cn/problem/P17533 "[JAG 2026 Summer Camp #1] Longest Symmetry")

观察题目的要求，$X_a+X_b=X_{a+i}+X_{b-i}$，说明 $X_{a+i}-X_{a}=X_{b}-X_{b-i}$，即原数组的差分数组在 $[a,b-1]$ 间是一个回文串。转化为求一个区间内最长回文串的长度。

看见回文串考虑 manacher，求出其每一位的回文半径 $p_i$，我们考虑求出每个中心的最长回文区间 $[L,R]$，注意这里是原数组的下标，易知 $L=\lfloor\frac{i-p_i+1}{2}\rfloor+1,R=\lfloor\frac{i+p_i-1}{2}\rfloor+1$，为了方便我们记中心为 $i+1$，因为 $L+R$ 正好等于 $i+1$。

考虑一个询问区间内有几种贡献方式，首先是 $[L,R]$ 完全包含在询问区间内部的，按 $r$ 扫描线，扫到 $R$ 就把 $X_R-X_L$ 加入数据结构中 $L$ 的位置，查询 $[l,n]$ 中的最大值。

然后是被左端被截断的，设其中心为 $c$，则串的范围是 $[l,c-l]$，注意此处下标为加入特殊字符后的数组下标。要求区间内至少有两个数，所以 $c\ge 2l+1$，且 $c-l\le r$，因为是被截断的所以 $L\le l$，考虑一棵线段树维护所有中心 $c$ 的 $L_c$，要求一个 $[2l+1,l+r]$ 内 $L_c\le l$ 的最大的 $c$，因为 $c$ 越大 $X_{c-l}$ 就越大，可以维护一个区间最小值做到。

区间右边被截断是类似的，用另一棵树维护区间最大值即可。

三个情况的答案取 $\max$ 即可。时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define LL long long
#define _int __int128
#define ull unsigned long long
#define pii pair<int,int>
#define fst first
#define scd second
#define pq priority_queue
#define mkp make_pair
#define popcount(x) __builtin_popcountll(x)
#define fo(i,l,r) for(int i=l;i<=r;i++)
#define rof(i,r,l) for(int i=r;i>=l;i--)
#define endl '\n'
int n,m;
const int N = 4e5+10;
const LL inf =1e15;
int c[N],p[N];
LL a[N],L[N],R[N],ans[N];
struct qy{
    int l,r,id;
}q[N];
vector<int>v[N],e[N];
struct sgt{
    #define ls p<<1
    #define rs p<<1|1
    LL mx[N<<2];
    void modify(int p,int l,int r,int x,LL v){
        if(l==r){
            mx[p]=max(mx[p],v);
            return;
        }
        int mid=(l+r)/2;
        if(x<=mid)modify(ls,l,mid,x,v);
        else modify(rs,mid+1,r,x,v);
        mx[p]=max(mx[ls],mx[rs]);
    }
    int query(int p,int l,int r,int ql,int qr){
        if(ql<=l&&r<=qr){
            return mx[p];
        }
        int mid=(l+r)/2,res=0;
        if(ql<=mid)res=max(res,query(ls,l,mid,ql,qr));
        if(qr>mid)res=max(res,query(rs,mid+1,r,ql,qr));
        return res;
    }
    void build(int p,int l,int r,LL *a){
        if(l==r){
            mx[p]=a[l];
            return;
        }
        int mid=(l+r)/2;
        build(ls,l,mid,a);
        build(rs,mid+1,r,a);
        mx[p]=max(mx[ls],mx[rs]);
    }
    int find(int p,int l,int r,int ql,int qr,int v){
        if(ql>qr||mx[p]<v||ql>r||qr<l)return -1;
        if(l==r)return l;
        int mid=(l+r)/2;
        int val=find(ls,l,mid,ql,qr,v);
        if(val!=-1)return val;
        return find(rs,mid+1,r,ql,qr,v);
    }
}T1,T3;
struct sgt2{
    #define ls p<<1
    #define rs p<<1|1
    LL mi[N<<2];
    void build(int p,int l,int r,LL *a){
        if(l==r){
            mi[p]=a[l];
            return;
        }
        int mid=(l+r)/2;
        build(ls,l,mid,a);
        build(rs,mid+1,r,a);
        mi[p]=min(mi[ls],mi[rs]);
    }
    int find(int p,int l,int r,int ql,int qr,LL v){
        if(ql>qr||mi[p]>v||ql>r||qr<l)return -1;
        if(l==r)return l;
        int mid=(l+r)/2;
        int val=find(rs,mid+1,r,ql,qr,v);
        if(val!=-1)return val;
        return find(ls,l,mid,ql,qr,v);
    }
}T2;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    fo(i,1,n){
        cin>>a[i];
    }
    fo(i,1,n-1)c[i]=a[i+1]-a[i];
    vector<int>s;
    int len=2*n-1;
    s.resize(len+10);
    fo(i,1,len){
        if(i&1)s[i]=0;
        else s[i]=c[i/2];
    }
    int cc=0,r=0;
    fo(i,1,len){
        if(i<r){
            p[i]=min(r-i,p[2*cc-i]);
        }else{
            p[i]=1;
        }
        while(i+p[i]<=len&&i-p[i]>=1&&s[i+p[i]]==s[i-p[i]])p[i]++;
        if(i+p[i]>r){
            r=i+p[i];
            cc=i;
        }
    }
    L[1]=inf;
    fo(i,1,len){
        int l=(i-p[i]+1)/2+1,r=(i+p[i]-1)/2+1;
        if(l<r){
            L[i+1]=l,R[i+1]=r;
            e[r].push_back(l);
        }else{
            L[i+1]=inf;
        }
    }
    cin>>m;
    fo(i,1,m){
        cin>>q[i].l>>q[i].r;q[i].id=i;
        v[q[i].r].push_back(i);
    }
    fo(i,1,n){
        for(auto x:e[i]){
            T1.modify(1,1,n,x,a[i]-a[x]);
        }
        for(auto x:v[i]){
            ans[x]=T1.query(1,1,n,q[x].l,n);
        }
    }
    len++;
    T2.build(1,1,len,L);
    fo(i,1,m){
        int cc=T2.find(1,1,len,2*q[i].l+1,q[i].l+q[i].r,q[i].l);
        if(cc!=-1){
            ans[i]=max(ans[i],a[cc-q[i].l]-a[q[i].l]);
        }
    }
    T3.build(1,1,len,R);
    fo(i,1,m){
        int cc=T3.find(1,1,len,q[i].l+q[i].r,2*q[i].r-1,q[i].r);
        if(cc!=-1){
            ans[i]=max(ans[i],a[q[i].r]-a[cc-q[i].r]);
        }
    }
    fo(i,1,m)cout<<ans[i]<<endl;
    return 0;
}
```
