竞选最复杂做法。

观察发现 $f(t)$ 就是满足 $t[1:x]=t[m-x+1:m]$ 的 $x$ 的个数。

对 $t=s_i+s_j$，记 $a=|s_i|$，$b=|s_j|$，$m=a+b$，border 长度 $x$ 分三类：

- $x=m$ 的平凡 border，每个 $(i,j)$ 都贡献 $1$，总共 $\frac{n(n-1)}{2}$。
- $x \le \min(a,b)$，前缀完全在 $s_i$ 内，后缀完全在 $s_j$ 内，条件简化为 $s_i[1:x]=s_j[b-x+1:b]$。
- $x>\min(a,b)$，令周期 $p=m-x$，则 $0<p<\max(a,b)$。设 $a \le b$，则 $p<b$，说明 $p$ 是 $s_j$ 的周期。

  进一步分析边界条件，当 $p \ge a$ 时，条件化简为 $s_i=s_j[p-a+1:p]$，也就是 $s_i$ 是 $s_j$ 的前缀 $s_j[1:p]$ 的后缀。

考虑怎么处理第二类和第三类。

对于第二类，维护一个哈希表，键为长度 $l$ 和哈希值，值为已经处理过的字符串中长度为 $l$ 的前缀的个数。对每个 $j$，先枚举 $s_j$ 的所有后缀，在哈希表中查匹配，累加答案；再把 $s_j$ 的所有前缀插入哈希表中。

对于第三类，预处理所有字符串的 AC 自动机，构建 fail 树并求出每个节点的进入和退出时间，方便后面用树状数组进行区间操作。

对每个 $j$:
 1. 用周期列表遍历 $s_j$ 的每个周期 $p$。
 2. 令 $x$ 为 $s_j$ 的长度 $p$ 前缀在 AC 自动机中的节点。
 3. 统计 fail 树上 $x$ 子树内的计数，即以 $s_j[1:p]$ 为后缀的已插入字符串个数，这个可以用树状数组实现。
 4. 处理完后，把 $s_j$ 自己的 match 节点在 fail 树上做子树 $+1$ 更新。

周期列表的求法为对 $s$ 求前缀函数 $\pi$，从 $\pi[|s-1|]$ 出发沿 border 链跳，得到所有 border 长度 $b_k$，对应周期 $|s|-b_k$。

时间复杂度 $\Omicron(\sum|s_i|\log\sum|s_i|)$。

:::info[代码]
```cpp
#include<bits/stdc++.h>
#define BUF 1<<20
#define IL inline
#define ll long long
#define ri register int
#define F(i,a,b) for(ri i=a;i<=b;i++)
#define FF(i,a,b) for(ri i=b;i>=a;i--)
#define u64 uint64_t
#define ull unsigned long long
#define i128 __int128
#define vec vector
#define vi vector<int>
#define vll vector<ll>
#define vb vector<bool>
#define prq priority_queue
#define pii pair<int,int>
#define pill pair<int,ll>
#define plli pair<ll,int>
#define um unordered_map
#define mii map<int,int>
#define us unordered_set
#define pb(x) push_back(x)
#define fi first
#define se second
#define fr() front()
#define bk() back()
#define beg() begin()
#define Fill(a,b) memset(a,b,sizeof(a))
#define Space putchar(' ')
#define Endl putchar('\n')
using namespace std;
const int N=1e6+5;
const ull BS=131;
const ll inf=0x3f3f3f3f3f3f3f3fLL;
const double eps=1e-9;
char buf[BUF],*p1=buf,*p2=buf;
#define getchar_unlocked()((p1==p2)&&(p2=(p1=buf)+fread(buf,1,BUF,stdin),p1==p2)?EOF:*p1++)
ull pw[N];
int n,st[N];
vec<string> str;
vi len;
vec<vec<ull>> h;
vec<vi> pr;
ll ans1,ans2,ans3,ans4;
struct Hash{
    size_t operator()(const pair<int,ull>&p)const{
        return hash<int>()(p.fi)^(hash<ull>()(p.se)>>1);
    }
};
um<pair<int,ull>,int,Hash> mp1,mp3;
struct ACAM{
    int tr[N][26],fail[N],match[N],tot,tin[N],tout[N],t;
    vi failt[N];
    IL void build(){
        tot=0;
        F(i,0,n-1){
            int p=0;
            F(j,0,len[i]-1){
                int c=str[i][j]-'a';
                if(!tr[p][c]) tr[p][c]=++tot;
                p=tr[p][c];
            }
            match[i]=p;
        }
        queue<int> q;
        F(c,0,25){
            if(tr[0][c]){ 
                fail[tr[0][c]]=0; 
                q.push(tr[0][c]); 
            }
        }
        while(!q.empty()){
            int u=q.front(); q.pop();
            F(c,0,25){
                if(tr[u][c]){
                    fail[tr[u][c]]=tr[fail[u]][c];
                    q.push(tr[u][c]);
                }
                else tr[u][c]=tr[fail[u]][c];
            }
        }
        F(i,1,tot) failt[fail[i]].pb(i);
        t=0;
        dfs(0);
    }
    IL void dfs(int u){
        tin[u]=++t;
        for(ri v:failt[u]) dfs(v);
        tout[u]=t;
    }
} acam;
struct BIT{
    ll t[N];
    IL int lowbit(int p){return p&-p;}
    IL void add1(int p,ll k){ 
        for(;p<=N;p+=lowbit(p)) t[p]+=k;
    }
    IL void add2(int l,int r,ll k){ 
        add1(l,k),add1(r+1,-k); 
    }
    IL ll sum(int p){ 
        ll res=0;
        for(;p;p-=lowbit(p)) res+=t[p]; 
        return res; 
    }
} bit;
IL int read(){
    int k=0,f=1;
    char c=getchar_unlocked();
    while(c<'0'||c>'9'){
        if(c=='-') f=-1;
        c=getchar_unlocked();
    }
    while(c>='0'&&c<='9') k=k*10+c-'0',c=getchar_unlocked();
    return k*f;
}
IL void write(ll x){
    if(x<0) putchar('-'),x=-x;
    if(x<10) putchar(x+'0');
    else write(x/10),putchar(x%10+'0');
}
IL vi get(string s){
    int m=s.size();
    vi pi(m),res;
    F(i,1,m-1){
        int j=pi[i-1];
        while(j>0&&s[i]!=s[j]) j=pi[j-1];
        if(s[i]==s[j]) j++;
        pi[i]=j;
    }
    int j=pi[m-1];
    while(j>0){
        res.pb(m-j);
        j=pi[j-1];
    }
    return res;
}
IL ull get_hash(int i,int l,int r){
    return h[i][r+1]-h[i][l]*pw[r-l+1];
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
//  freopen(".in","r",stdin);
//  freopen(".out","w",stdout);
    cin>>n;
    str.resize(n),len.resize(n),h.resize(n),pr.resize(n);
    F(i,0,n-1){
        cin>>str[i];
        len[i]=str[i].size();
        h[i].resize(len[i]+1);
        h[i][0]=0;
        F(j,0,len[i]-1)
            h[i][j+1]=h[i][j]*BS+(ull)(str[i][j]-'a'+1);
        pr[i]=get(str[i]);
    }
    pw[0]=1;
    F(i,1,N-1) pw[i]=pw[i-1]*BS;
    acam.build();
    F(j,0,n-1){
        F(i,1,len[j]){
            ull suf=get_hash(j,len[j]-i,len[j]-1);
            auto it=mp1.find({i,suf});
            if(it!=mp1.end()) ans1+=it->se;
        }
        F(i,1,len[j]){
            ull pre=get_hash(j,0,i-1);
            mp1[{i,pre}]++;
        }
        for(ri d:pr[j]){
            ull pre=get_hash(j,0,d-1);
            auto it=mp3.find({d,pre});
            if(it!=mp3.end()) ans3+=it->se;
        }
        for(ri d:pr[j]){
            ull suf=get_hash(j,len[j]-d,len[j]-1);
            mp3[{d,suf}]++;
        }
        int p=0;
        st[0]=0;
        F(i,0,len[j]-1){
            p=acam.tr[p][str[j][i]-'a'];
            st[i+1]=p;
        }
        for(ri d:pr[j]){
            int nd=st[d];
            ans2+=bit.sum(acam.tin[nd]);
        }
        int u=acam.match[j];
        bit.add2(acam.tin[u],acam.tout[u],1);
    }
    ans4=1LL*n*(n-1)/2;
    write(ans1+ans2+ans3+ans4);
    return 0;
}
```
:::
