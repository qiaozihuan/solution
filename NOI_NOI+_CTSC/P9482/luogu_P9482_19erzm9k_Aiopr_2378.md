### 解题思路

快速比较若干子串对的字典序貌似比较困难。我们可以将问题放宽一点，尝试比较一个后缀和若干前缀的反转的字典序。具体来说，我们将比较 $S[i:i+l-1]$ 和 $S[i+l:i+2l−1]^R$ 转化成比较 $S[i:n]$ 和 $S[1:i+2l-1]^R$。这样就有一些优势：

- 在多组比较中，其中的一个串是固定的 $S[i:n]$。
- 作比较的另一个串，也就是前缀的结束位置在奇数或偶数处形成了一个区间。

为了让问题形式变得更美观，我们考虑将 $S^R$ 拼接到 $S$ 的后面形成新串 $T=SS^R$。发现问题又变成了比较一个后缀和开始位置位于一个区间中的后缀的字典序关系。

![](https://cdn.luogu.com.cn/upload/image_hosting/60y87tcw.png)

发现比较 $A$ 和 $B$ 相当于比较 $A$ 和 $C$。

我们使用后缀数组求出每个后缀的排名，记作 $rnk$。一组询问 $(i,r)$ 相当于询问满足如下限制的后缀 $suf_p$ 数量：

- $p\in[2n-i-2r+2,2n-i]$；
- $p\mod 2\equiv i$；
- $rnk_p>rnk_i$。

这是一个二维数点问题，离线可以使用树状数组解决。

当 $S[i:i+l−1]$ 与 $S[i+l:i+2l−1]^R$ 完全相等的时候，这个位置是不能被统计到答案里去的。但由于我们比较的是后缀，可能就会存在 $rnk_{2n-i-2l+2}>rnk_i$ 然后被统计到的情况．我们需要将这类情况造成的贡献去掉。
    
出现这种情况的时候，有 $S[i:i+2l−1]$ 为回文串.那么我们要去掉的是：以 $i$ 开头的回文前缀，并且其可能被统计入答案。

![](https://cdn.luogu.com.cn/upload/image_hosting/nqvpefs7.png)

比较绿色回文串对应的两后缀（蓝色箭头）和比较红色回文串对应的两后缀（灰色箭头）本质上是在比较黄色箭头对应的两后缀。因为回文部分是相同的，我们直接跳过不比较也不会对比较结果产生影响。

那么可以这样做：预处理每个回文中心的极长回文半径（可以使用 manacher 或者 hash+二分）。并在极长回文半径处检查，这个中心的回文串是否可以被统计入非法答案。考虑一组以 $mid$ 为回文中心的 $S[L:R]$ 的极长回文串，对于一组询问 $(i,r)$ 需要减去的非法贡献就是：

- $L\le i \le  mid$；
- $r\ge mid$

的个数。这也是二维数点问题，使用树状数组解决。

时间复杂度 $O(n\log n)$。

### 参考代码

```cpp
#include<iostream>
#include<cstring>
#include<vector>
using namespace std;
#define MAXN 200005
#define lowbit(x) (x&(-x))
struct node{
    int i,r;
}ask[MAXN];
struct scan{
    int l,r,id,op;
};
int ID,T,n,Q,m,ans[MAXN],d[MAXN<<1];
char t[MAXN<<1];
struct BIT{
    int tree[MAXN];
    void add(int x,int k){
        while(x<=n){
            tree[x]+=k;
            x+=lowbit(x);
        }
    }
    int sum(int x){
        int w=0;
        while(x){
            w+=tree[x];
            x-=lowbit(x);
        }
        return w;
    }
    int query(int l,int r){
        return sum(r)-sum(l-1);
    }
    void clear(){
        memset(tree,0,sizeof(tree));
    }
}b[2],pb;
int x[MAXN],y[MAXN],c[MAXN],lstx[MAXN],sa[MAXN],rnk[MAXN],height[MAXN];
char s[MAXN];
vector<scan> qry[MAXN],q2[MAXN],pal[MAXN];
void init(){
    memset(x,0,sizeof(x));
    memset(y,0,sizeof(y));
    memset(lstx,0,sizeof(lstx));
    memset(sa,0,sizeof(sa));
    memset(rnk,0,sizeof(rnk));
    memset(height,0,sizeof(height));
    memset(d,0,sizeof(d));
    memset(t,0,sizeof(t));
    memset(ans,0,sizeof(ans));
    b[1].clear(),b[0].clear(),pb.clear();
    for(int i=0;i<=n+5;i++){
        qry[i].clear();
        q2[i].clear();
        pal[i].clear();
    }
}
void getsa(){
    m='z';
    for(int i=1;i<=m;i++) c[i]=0;
    for(int i=1;i<=n;i++) c[x[i]=s[i]]++;
    for(int i=2;i<=m;i++) c[i]+=c[i-1];
    for(int i=n;i;i--) sa[c[x[i]]--]=i;
    for(int k=1;k<=n;k<<=1){
        int num=0;
        for(int i=n-k+1;i<=n;i++) y[++num]=i;
        for(int i=1;i<=n;i++) if(sa[i]>k) y[++num]=sa[i]-k;
        for(int i=1;i<=m;i++) c[i]=0;
        for(int i=1;i<=n;i++) c[x[i]]++;
        for(int i=2;i<=m;i++) c[i]+=c[i-1];
        for(int i=n;i;i--) sa[c[x[y[i]]]--]=y[i];
        memcpy(lstx,x,sizeof(x));
        memset(x,0,sizeof(x));
        num=1,x[sa[1]]=1;
        for(int i=2;i<=n;i++){
            if(lstx[sa[i]]==lstx[sa[i-1]]&&lstx[sa[i]+k]==lstx[sa[i-1]+k]) x[sa[i]]=num;
            else x[sa[i]]=++num;
        }
        m=num;
        if(n==m) break;
    }
}
void manacher(){
    t[0]='$';
    int k=0;
    t[++k]='#';
    for(int i=1;i<=n/2;i++){
        t[++k]=s[i];
        t[++k]='#';
    }
    d[1]=1;
    for(int l=0,r=-1,i=2;i<=k;i++){
        if(i<=r) d[i]=min(r-i+1,d[l+r-i]);
        while(t[i+d[i]]==t[i-d[i]]) d[i]++;
        if(i+d[i]-1>r) r=i+d[i]-1,l=i-d[i]+1;
        if(t[i]=='#'&&d[i]>1) pal[i/2].push_back({(i-d[i]+2)/2,(i+d[i]-1)/2});
    }
}
void geth(){
    for(int i=1;i<=n;i++) rnk[sa[i]]=i;
    for(int j=0,i=1;i<=n;i++){
        if(rnk[i]==1) continue;
        if(j) j--;
        while(i+j<=n&&sa[rnk[i]-1]+j<=n&&s[i+j]==s[sa[rnk[i]-1]+j]) j++;
        height[rnk[i]]=j;
    }
}
int main(){
    ios::sync_with_stdio(0);
    cin>>ID>>T;
    while(T--){
        cin>>n>>Q>>(s+1);
        for(int i=1;i<=Q;i++) cin>>ask[i].i>>ask[i].r;
        for(int i=1;i<=n;i++) s[n*2-i+1]=s[i];
        n<<=1;
        init();
        getsa();
        geth();
        manacher();
        for(int i=1;i<=Q;i++){
            int p=ask[i].i,r=ask[i].r;
            qry[rnk[p]].push_back({n-p-r*2+2,n-p+1,i});
            if(p>1) q2[p-1].push_back({1,p,i,1});
            q2[p+r-1].push_back({1,p,i,-1});
        }
        for(int i=n;i;i--){
            if(sa[i]>n/2) b[sa[i]&1].add(sa[i],1);
            for(auto v:qry[i]){
                ans[v.id]=b[(v.r+1)&1].query(v.l,v.r);
            }
        }
        for(int i=1;i<=n/2;i++){
            for(auto v:pal[i]){
                if(rnk[n-v.l+1]>rnk[v.r]) pb.add(v.l,1);
            }
            for(auto v:q2[i]) ans[v.id]+=v.op*pb.sum(v.r);
        }
        for(int i=1;i<=Q;i++) cout<<ans[i]<<endl;
    }
    return 0;
}
```
