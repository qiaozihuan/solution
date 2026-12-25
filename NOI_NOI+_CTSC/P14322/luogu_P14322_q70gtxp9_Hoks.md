## 前言
要是学校是 $6$ 点吃饭应该就能赛时杀了。

部分分好像，真的有点关系的只有 $n,m\le10^5$。
## 思路分析
这个式子看着就很难啊，又是区间 $\max$ 做模数又是取模的，先考虑怎么做一部分的东西吧。

不妨优先考虑 $\max_{l\le i\le j}a_i$ 这个东西怎么搞。

考虑将其分为值相同的若干个连续段，然后我们需要考虑的就是快速拆分连续段。

快速拆分也太困难了，所以正难则反，我们不要升序枚举 $l$，倒过来降序枚举 $l$，那就是快速合并连续段。

具体的我们预处理出第一个大于 $a_l$ 的位置 $nxt_l$，那么我们就是要合并 $[l,nxt_l)$ 间的所有连续段。

分析下复杂度，连续段总数是 $n$ 的，每次合并都会至少 $-1$，最多合并 $O(n)$ 次，只要支持 polylog 快速合并就完事了。

然后现在的问题就变成了，若干连续段，连续段 $[l,r]$ 权值定义为满足 $b_i\equiv x\pmod{a_l},i\in[l,r]$ 的 $i$ 的个数。

然后支持两种操作：
1. 合并两段连续段。
2. 求若干连续段权值和再加上一段前缀的权值。

注意到 $x$ 是一开始就给定的，所以我们不妨把式子变成 $a_l\mid(b_i-x),i\in[l,r]$，然后令 $b_i\leftarrow b_i-x$，就变成 $a_l\mid(b_i-x),i\in[l,r]$。

然后这个查询其实就是先把连续段重复的去掉，直接询问 $[l,r]$ 这段的权值，无脑先差分一下都变成后缀。

然后这个有点像树剖维护单点加子树查/路径加单点查这样的东西。

我们可以考虑查询的时候枚举 $a_l$ 的倍数或者加入 $b_i$ 的所有因子单点查。

显然这题我们肯定选择后者了，那么复杂度就是 $O(nd(V))$，查表可得 $d(V)=240$，随便过说是。
## 代码
然后你开始写了。

然后你开始存因子了。

然后你尝试了 `vector` 和链式前向星。

然后你还是 MLE 飞了。

最后换了质数筛存最小质因子然后 `dfs` 找所有因数，总算过了。

所以还是放一下代码好了，写的比较丑本来空间复杂度常数就大一点。

`dfs` 那一段写的比较开心所以开始乱命名了。
```cpp
#include<bits/stdc++.h>
namespace Hoks
{
    #define ls (p<<1)
    #define rs (ls|1)
    #define mid ((L+R)>>1)
    // #define int long long
    using namespace std;
    const int N=1e6+10,B=800,M=1e2+10,V=1e6,mod=1e9+7,INF=0x3f3f3f3f;
    struct BIT//binary_indexed_tree
    {
        int c[N*6],n;BIT(){memset(c,0,sizeof c);}
        void modify(int x,int v){for(;x<=n;x+=x&-x) c[x]+=v;}
        int query(int x){int res=0;for(;x;x-=x&-x) res+=c[x];return res;}
        void mdf(int l,int r,int v){modify(l,v),modify(r+1,-v);}
        int qry(int l,int r){return query(r)-query(l-1);}
    }tt;
    struct query{int x,f,md,id;}qq[N*6];
    int n,m,x,tot,cnt,a[N],b[N],nxt[N];
    pair<int,int> s[N];
    int ans[N*6],q[N],p[N],mp[N],cntt;
    struct qqqqqq{int l,r,id;}l[N];
    int oisdf[100],dsofweo[100],ttttttgggggg;
    namespace Fast_IO
    {
        static char buf[1000000],*paa=buf,*pd=buf,out[10000000];int length=0;
        #define getchar() paa==pd&&(pd=(paa=buf)+fread(buf,1,1000000,stdin),paa==pd)?EOF:*paa++
        inline int read()
        {
            int x(0),t(1);char fc(getchar());
            while(!isdigit(fc)){if(fc=='-') t=-1;fc=getchar();}
            while(isdigit(fc)) x=(x<<1)+(x<<3)+(fc^48),fc=getchar();
            return x*t;
        }
        inline void flush(){fwrite(out,1,length,stdout);length=0;}
        inline void put(char c){if(length==9999999) flush();out[length++]=c;}
        inline void put(string s){for(char c:s) put(c);}
        inline void print(long long x)
        {
            if(x<0) put('-'),x=-x;
            if(x>9) print(x/10);
            put(x%10+'0');
        }
        inline bool chk(char c) { return !(c=='?'||c=='#'||c=='('||c==')'||c==':'||c>='a'&&c<='z'||c>='A'&&c<='Z'||c>='0'&&c<='9'); }
        inline bool ck(char c) { return c!='\n'&&c!='\r'&&c!=-1&&c!=' '; }
        inline void rd(char s[],int&n)
        {
            s[++n]=getchar();
            while(chk(s[n])) s[n]=getchar();
            while(ck(s[n])) s[++n]=getchar();
            n--;
        }
    }
    using namespace Fast_IO;
    inline void get_prime(int n)
    {
        mp[1]=1,p[1]=0;
        for(int i=2;i<=n;i++)
        {
            if(!mp[i]) p[++cntt]=i,mp[i]=i;
            for(int j=1;j<=cntt&&i*p[j]<=n;j++)
            {
                mp[i*p[j]]=p[j];
                if(i%p[j]==0) break;
            }
        }
    }
    inline void getnxt()
    {
        stack<pair<int,int>>s;s.emplace(INF,n+1);
        for(int i=n;i>=1;i--)
        {
            while(s.top().first<a[i]) s.pop();
            nxt[i]=s.top().second;s.emplace(a[i],i);
        }
    }
    inline void add(int l,int r)
    {
        qq[++tot]={l,1,a[l],cnt};
        if(r<n) qq[++tot]={r+1,-1,a[l],cnt};
    }
    inline void getq()
    {
        int t=0;
        for(int i=n,p=1;i>=1;i--)
        {
            while(t&&nxt[s[t].first]-1<nxt[i]) t--;
            s[++t]={i,++cnt};add(i,nxt[i]-1);
            while(l[p].l==i)
            {
                int L=1,R=t,res=0,w=l[p].r;
                while(L<=R) if(s[mid].first>w) L=mid+1;else res=mid,R=mid-1;
                q[l[p].id]=s[res].second;cnt++;add(s[res].first,w);p++;
            }
        }
    }
    inline bool cmp(query x,query y){return x.x>y.x;}
    inline void dfs(int u,int s)
    {
        if(u==cntt+1) return a[s]++,void();
        for(int i=0,w=1;i<=dsofweo[u];i++,w*=oisdf[u]) dfs(u+1,s*w);
    }
    inline void add(int x)
    {
        cntt=0;if(!x) return ttttttgggggg++,void();
        while(x!=1)
            if(oisdf[cntt]==mp[x]) dsofweo[cntt]++,x/=mp[x];
            else oisdf[++cntt]=mp[x],dsofweo[cntt]=1,x/=mp[x];
        dfs(1,1);
    }
    inline void calc()
    {
        sort(qq+1,qq+1+tot,cmp);
        for(int i=1;i<=n;i++) a[i]=0;
        for(int i=n,l=1;i>=1;i--)
        {
            add(b[i]);
            while(qq[l].x==i) ans[qq[l].id]+=qq[l].f*(a[qq[l].md]+ttttttgggggg),l++;
        }
        // for(int i=1;i<=tot;i++) cout<<qq[i].x<<" "<<qq[i].f<<" "<<qq[i].id<<" "<<qq[i].md<<" "<<ans[qq[i].id]<<endl;
    }
    inline void solveq()
    {
        int t=0;tt.n=cnt;cnt=0;
        for(int i=n,p=1;i>=1;i--)
        {
            while(t&&nxt[s[t].first]-1<nxt[i]) tt.modify(s[t].second,-ans[s[t].second]),t--;
            s[++t]={i,++cnt};tt.modify(cnt,ans[cnt]);
            while(l[p].l==i) cnt++,b[l[p].id]=tt.qry(q[l[p].id]+1,cnt)+ans[cnt],p++;
        }
    }
    inline bool cmpp(qqqqqq x,qqqqqq y){return x.l>y.l;}
    inline void solve()
    {
        n=read(),m=read(),x=read();
        for(int i=1;i<=n;i++) a[i]=read();
        for(int i=1;i<=n;i++) b[i]=abs(read()-x);
        for(int i=1;i<=m;i++) l[i].l=read();
        for(int i=1;i<=m;i++) l[i].r=read(),l[i].id=i;
        sort(l+1,l+1+m,cmpp);
        getnxt();getq();calc();solveq();
        for(int i=1;i<=m;i++) print(b[i]),put(' ');
    }
    inline void main()
    {
        int T=1;get_prime(V);
        // T=read();
        while(T--) solve();
        genshin:;flush();
    }
}
signed main()
{
    Hoks::main();return 0;
}
```
