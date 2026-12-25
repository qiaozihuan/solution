### 题意：
给定一个长度为 $n$ 的序列 $x$，和一个长度为 $m$ 的序列 $y$，定义矩阵中第 $i$ 行第 $j$ 列的权值为 $x_i\oplus y_j$， $p$ 次询问，每次询问求出 $u$ 到 $d$ 行 $l$ 到 $r$ 列的矩阵中第 $k$ 大的权值。

### 题目分析：
求第几大的权值又是异或，我们不难想到 $trie$ 树，由于每次只取一段区间内的数，我们不难想到可持久化。我们发现询问 $p$ 的次数和行数 $n$ 都是很小的我们可以考虑在每次询问枚举每行。那么我们就在列上建立可持久化字典树。首先我们可以想到一个很直接的方法，由于答案是单调的，我们可以二分答案找到大于等于 $mid$ 的个数来判断可行性。但由于我们外层有一个二分内层又有一个查询且值域是很大的，我们的时间复杂度是 $O(np\log^2{V})$ 的，无法通过。

我们考虑有没有更优的方法，由于每个位为一的个数是好求的，我们按位考虑答案，可以求出大于当前答案的数的个数，来求出每一位。具体的，我们从大到小枚举每一位，对于每一个 $x_i$ 记录当前走到 $trie$ 树的哪个位置，类似于树套树的思想。先求出当前位选 $1$ 能选到的个数，若大于等于 $k$ 就说明答案该位为 $1$，否则就说明答案该位为 $0$，且已有为 $1$ 个数个权值大于它，我们将剩下需要找的个数 $k$ 减去这个个数即可，类似于线段树二分。时间复杂度 $O(np\log{V})$

### 代码：
#### 二分版本代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=3e5+10;
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int n,m,x[N],y[N],p,trie[N*35][2],num[N*35];
int rt[N],cnt=0,u,d,l,r,k;
inline void insert(int p,int v,int x){
    for(int i=31;i>=0;i--){
        int now=((x>>i)&1);
        trie[p][!now]=trie[v][!now];
        trie[p][now]=++cnt;
        num[p]=num[v]+1;p=trie[p][now];v=trie[v][now];
    }
    num[p]=num[v]+1;
}
inline int query(int p,int v,int k,int x){//k异或区间v到p的数比x大或等于的个数
    int ans=0;
    for(int i=31;i>=0;i--){
        if(p==0 && v==0) break;
        int kb=(k>>i)&1,xb=(x>>i)&1;
        int same=kb,opp=kb^1;
        if(xb==0){
            int add=num[trie[p][opp]]-num[trie[v][opp]];
            ans+=add;p=trie[p][same];v=trie[v][same];
        }else{p=trie[p][opp];v=trie[v][opp];}
    }   
    return ans;
}
signed main(){
    cin.tie(0);cout.tie(0);
    n=read();m=read();
    rt[0]=0;
    for(int i=1;i<=n;i++) x[i]=read();
    insert(rt[0],0,0);
    for(int i=1;i<=m;i++){
        y[i]=read();
        rt[i]=++cnt;
        insert(rt[i],rt[i-1],y[i]);
    } 
    p=read();
    while(p--){
        u=read();d=read();l=read();r=read();k=read();
        ll L=0,R=(1ll<<31+1),ans;
        while(L<=R){
            ll mid=(L+R)>>1;
            int num=0;
            for(int i=u;i<=d;i++) num+=query(rt[r],rt[l-1],x[i],mid);
            if(num<=k-1) ans=mid,R=mid-1;
            else L=mid+1;
        }
        write(ans);putchar('\n');
    }
    return 0;
}
```
#### 正解代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const int N=3e5+10;
inline ll read(){
    ll w=0,f=1;
    char ch=getchar();
    while(ch<'0' || '9'<ch){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while('0'<=ch && ch<='9'){
        w=(w<<3)+(w<<1)+(ch^48);
        ch=getchar();
    }
    return w*f;
}
inline void write(ll x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>=10) write(x/10);
    putchar(x%10+'0');
}
int n,m,x[N],y[N],p,p1[N],p2[N],trie[N*35][2],num[N*35];
int rt[N],cnt=0,u,d,l,r,k;
inline void insert(int p,int v,int x){
    for(int i=30;i>=0;i--){
        int now=((x>>i)&1);
        trie[p][!now]=trie[v][!now];
        trie[p][now]=++cnt;
        num[p]=num[v]+1;p=trie[p][now];v=trie[v][now];
    }
    num[p]=num[v]+1;
}
signed main(){
    cin.tie(0);cout.tie(0);
    n=read();m=read();
    rt[0]=0;
    for(int i=1;i<=n;i++) x[i]=read();
    insert(rt[0],0,0);
    for(int i=1;i<=m;i++){
        y[i]=read();
        rt[i]=++cnt;
        insert(rt[i],rt[i-1],y[i]);
    } 
    p=read();
    while(p--){
        u=read();d=read();l=read();r=read();k=read();
        for(int i=u;i<=d;i++) p1[i]=rt[r],p2[i]=rt[l-1];
        int ans=0;
        for(int i=30;i>=0;i--){
            int cnt=0;
            for(int j=u;j<=d;j++){
                int xb=(x[j]>>i)&1;
                int same=xb,opp=xb^1;
                cnt+=num[trie[p1[j]][opp]]-num[trie[p2[j]][opp]];
            }
            // cerr<<cnt<<' ';
            if(cnt>=k){
                ans|=(1<<i);
                for(int j=u;j<=d;j++){
                    int xb=(x[j]>>i)&1;
                    int opp=xb^1;
                    p1[j]=trie[p1[j]][opp];
                    p2[j]=trie[p2[j]][opp];
                }
            }else{
                k-=cnt;
                for(int j=u;j<=d;j++){
                    int xb=(x[j]>>i)&1;
                    int same=xb;
                    p1[j]=trie[p1[j]][same];
                    p2[j]=trie[p2[j]][same];
                }
            }
        }
        // cerr<<'\n';
        write(ans);putchar('\n');
    }
    return 0;
}
```
