> 谨以此题解致敬我第一道场上首杀。

题目风格还是有点 Ynoi 的。

题意很明确，这里不再赘述。

首先一个很明显的性质，对于任意偶数 $x$，由于 $x$ 的二进制最低位为 $0$，因此 $x \oplus 1=x + 1$。

考虑怎么分组。假设此时我们有一个偶数 $x$ 和一个 $1$，若它们被分在不同组，产生的贡献为 $x \times 1$ 也就是 $x$；若将它们合并至同一组，产生的贡献为 $x+1$。

因此，将一个偶数 $x$ 和 $1$ 合并，等价于将乘积乘上 $\frac{x+1}{x}$。

由于对于任意非零偶数 $x$，$\frac{x+1}{x}$ 随着 $x$ 的增大而减小，为了最大化乘积，应该优先选择区间内最小的偶数来与 $1$ 合并。设区间内 $1$ 的个数为 $c_1$，偶数的个数为 $c_e$，则可合并的次数 $k=\min(c_1,c_e)$。

问题转化为：从区间中选出最小的 $k$ 个非零偶数，将它们分别乘以 $\frac{x+1}{x}$，其余数不变，求乘积。

这个玩意显然是可以用主席树来维护的。

定义函数 $f(x)=\frac{x+1}{x} \bmod 998244353$。

构建一珂主席树，版本 $i$ 对应前缀 $[1,i]$，树按照离散化后偶数值的大小来建树，每个节点维护两个信息：

1. 该值域区间内偶数的个数。
2. 该值域区间内所有偶数的 $f(x)$ 的乘积。

查询的时候返回前 $k$ 小 $f(x)$ 的乘积。

接下来考虑怎么回答每一个询问 $q_i$。

定义 $\text{ans}$ 为区间 $[l,r]$ 内所有非 $0$、$1$、偶数、$998244353$ 的倍数的数之积。

先检查可合并的次数 $k$，若 $k=0$，那么直接输出 $\text{ans}$；否则用主席树查询区间内最小的 $k$ 个偶数的 $f(x)$ 乘积，用 $\text{ans}$ 乘上，模 $998244353$ 后输出。

注意要处理一些边界情况。

这题就做完了，时间复杂度为 $\Omicron(n \log n)$。

不过实现上要注意，不要在主席树查询的时候才用快速幂，这样复杂度会多个 $\log mod$，大概 $30$ 左右，容易 T 飞，我赛时代码赛后过不了就是因为这个。

贴个赛后代码：

:::info[代码]
```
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
using namespace std;
const int N=1e6+5,mod=998244353;
const ll inf=0x3f3f3f3f3f3f3f3fLL;
const double eps=1e-9;
char buf[BUF],*p1=buf,*p2=buf;
#define getchar_unlocked() ((p1==p2)&&(p2=(p1=buf)+fread(buf,1,BUF,stdin),p1==p2)?EOF:*p1++)
int n,q,l,r,a[N],cnt1[N],cnt2[N],cnt3[N],cnt4[N],cnt5[N],cnt6[N],idx,rt[N];
vi vs;
ll pre[N],inv[N];
IL int qpow(ll a,int e){
    ll res=1;
    while(e){
        if(e&1) (res*=a)%=mod;
        (a*=a)%=mod;
        e>>=1;
    }
    return res;
}
struct SGT{
    struct Tree{
        int sum,cnt,l,r,invs;
    }tr[N*30];
    IL int update(int pre,int l,int r,int pos,int k,int vk){
        int p=++idx;
        tr[p]=tr[pre];
        tr[p].cnt++;
        tr[p].sum=(ll)tr[pre].sum*k%mod;
        tr[p].invs=(ll)tr[pre].invs*vk%mod;
        if(l!=r){
            int mid=(l+r)>>1;
            if(pos<=mid) tr[p].l=update(tr[pre].l,l,mid,pos,k,vk);
            else tr[p].r=update(tr[pre].r,mid+1,r,pos,k,vk);
        }
        return p;
    }
    IL int query(int R,int L,int l,int r,int k){
        if(k==0) return 1;
        if(l==r){
            int v=vs[l-1];
            ll f=(ll)(v+1)*qpow(v,mod-2)%mod;
            return qpow(f,k);
        }
        int mid=(l+r)>>1;
        int lcnt=tr[tr[R].l].cnt-tr[tr[L].l].cnt;
        ll lsum=(ll)tr[tr[R].l].sum*tr[tr[L].l].invs%mod;
        if(lcnt>=k) return query(tr[R].l,tr[L].l,l,mid,k);
        else return lsum*query(tr[R].r,tr[L].r,mid+1,r,k-lcnt)%mod;
    }
} sgt;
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
IL void write(int x){
    if(x<0) putchar('-'),x=-x;
    if(x<10) putchar(x+'0');
    else write(x/10),putchar(x%10+'0');
}
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);
    // freopen(".in","r",stdin);
    // freopen(".out","w",stdout);
    n=read(),q=read();
    F(i,1,n) a[i]=read();
    F(i,1,n){
        if(a[i]%2==0&&a[i]!=0) vs.pb(a[i]);
    }
    sort(vs.beg(),vs.end());
    vs.erase(unique(vs.beg(),vs.end()),vs.end());
    int m=vs.size();
    sgt.tr[0].l=sgt.tr[0].r=sgt.tr[0].cnt=0;
    sgt.tr[0].sum=sgt.tr[0].invs=1;
    pre[0]=inv[0]=1;
    F(i,1,n){
        cnt1[i]=cnt1[i-1]+(a[i]==1);
        cnt2[i]=cnt2[i-1]+(a[i]%2==0&&a[i]!=0);
        cnt3[i]=cnt3[i-1]+(a[i]!=0);
        cnt4[i]=cnt4[i-1]+(a[i]%mod==0&&a[i]!=0);
        cnt5[i]=cnt5[i-1]+(a[i]%2==0&&a[i]!=0&&a[i]<mod-1);
        cnt6[i]=cnt6[i-1]+(a[i]==mod-1);
        pre[i]=pre[i-1];
        if(a[i]!=0&&a[i]!=1&&a[i]%mod!=0) pre[i]=pre[i]*a[i]%mod;
        inv[i]=qpow(pre[i],mod-2);
        if(a[i]%2==0&&a[i]!=0&&a[i]%mod!=0&&(a[i]+1)%mod!=0){
            int pos=lower_bound(vs.beg(),vs.end(),a[i])-vs.beg()+1;
            int f=(ll)(a[i]+1)*qpow(a[i],mod-2)%mod;
            int vf=(ll)a[i]*qpow(a[i]+1,mod-2)%mod;
            rt[i]=sgt.update(rt[i-1],1,m,pos,f,vf);
        } 
		else{
            rt[i]=rt[i-1];
        }
    }
    while(q--){
        l=read(),r=read();
        if(cnt3[r]-cnt3[l-1]==0){
            write(0);
			putchar('\n');
            continue;
        }
        if(cnt4[r]-cnt4[l-1]>0){
            write(0);
			putchar('\n');
            continue;
        }
        int c1=cnt1[r]-cnt1[l-1];
        int ce=cnt2[r]-cnt2[l-1];
        int k=min(c1,ce);
        ll p=pre[r]*inv[l-1]%mod;
        if(k==0){
            write(p);
			putchar('\n');
            continue;
        }
        if(k>cnt5[r]-cnt5[l-1]&&cnt6[r]-cnt6[l-1]>0){
        	write(0);
			putchar('\n');
            continue;
		}
        if(k>sgt.tr[rt[r]].cnt-sgt.tr[rt[l-1]].cnt){
        	write(0);
			putchar('\n');
            continue;
		}
        ll q1=sgt.query(rt[r],rt[l-1],1,m,k);
        write(p*q1%mod);
		putchar('\n');
    }
    return 0;
}
```
:::

[赛时 AC 记录](https://www.luogu.com.cn/record/292364353)。

upd on 2026.8.15：@[___love___](https://www.luogu.com.cn/user/2211688) 给出了一组 [Hack](https://www.luogu.me/paste/z6loj9w3)，修正了题解代码。
