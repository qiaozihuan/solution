一个细节很多的板题，很适合很长时间没写过线性基和线段树分治的复习模板，同时这个题 $\log$ 很大的性质促使我去查阅了很多资料了解了线性基的一些信息。

线性基这个东西确实有点冷门，其实主要是容易被一些概念吓到，这里我不提任何概念，只介绍一下算法流程，以用于说明时间复杂度。

### 插入

开一个大小为 $\log$ 的数组，从高到低枚举要插入的数 $x$ 的二进制位。

* 第 $i$ 位是 $1$。
  * $a[i]\ne 0,x\gets x \operatorname{xor} a[i]$。
  * $a[i]=0,a[i]=x$

容易发现这个东西的时间复杂度是位数乘异或运算的时间复杂度的，这里我们认为位数是 $O(\log V)$，异或运算是 $O(\dfrac{\log V}{w})$ 所以时间复杂度是 $O(\dfrac{\log^2V}{w})$ 的。

### 查询
每一位异或上这一位存的值，如果异或后使答案扩大则更新。

不难发现，时间复杂度也是 $O(\dfrac{\log^2V}{w})$ 的。

### 合并

将一个线性基的数组里存的所有数插入到另一个线性基。

注意到很多线性基的文章会说这个过程是高斯消元，而高斯消元时可以规约矩阵乘法的，所以这个过程绝对不可能低于 $3$ 次，时间复杂度是 $\dfrac{\log^3V}{w}$ 的。

虽然大部分文章会少一个 $\log$，但实际上是因为大部分时候 $\log V=w$，对于本题，就正好是 $\log V$ 远大于 $w$ 的情况。

### 修改

相当于先删除再插入，在线是可以 $O(\dfrac{\log^3V}{w})$ 实现删除的，对于本题没什么用，考虑到线性基的性质，插入顺序不重要，所以可以考虑线段树分治。

对于修改操作，我们可以暴力处理，时间复杂度是 $O(\dfrac{nmq}{w})$ 的，先在我们只需要讨论插入到线段树的修改的个数就好了。

首先，$a[1],a[2],\dots,a[n]$ 的线性基和 $a[1]\operatorname{xor}0,a[2]\operatorname{xor}a[1],\dots,a[n]\operatorname{xor}a[n-1]$ 相同，因为可以考虑用 $a[1]$ 和 $a[2]\operatorname{xor}a[1]$ 造出一个 $a[2]$ 然后归纳得到整个原序列，所以区间异或可以转化为单点异或，每次只需要改两个位置，区间赋值可以转化为单点修改和区间清零，定义势能为异或差分数组的全局 $0$ 的个数，每次区间赋值会让势能增加一些，同时减少不超过 $2$，由于势能上界是 $O(n)$ 的，减少量是 $O(1)$ 的，所以势能变化量的和均摊下来是 $O(n+q)$ 的，插入的修改个数等于势能变化量，所以线段树分治的时间复杂度是 $O(\dfrac{(n+q)m^2\log q}{w})$ 的。

说一些细节，```bitset``` 没有重载比较运算符，所以要手写，由于我们不太能轻松的取出 ```bitset``` 的整块，所以这个地方必须手写 ```bitset``` 才能保证时间复杂度除 $w$，关于手写 ```bitset```，寻址的时候需要翻转下标，就是说查询某块的第 $i$ 位是左移 $63-i$ 而不是 $i$，否则比较大小的时候会出问题，第一次写容易注意不到。

先在介绍几种好实现的造出要插入哪些修改的写法，首先我们并不需要手算推式子推出位置，然后不断推错不断修改一些是否加一减一的常数并对程序进行 dfs，完全可以直接暴力检查哪些位置需要修改，这样其实已经比较好写了，但是这里面还要考虑上一次修改的时间，并且思考这次修改的时间区间的起点是否比上次加一，或者记的这个时间数组到底是时间区间的右端点还是右端点加一这类的问题（起码我们把位置上的细节消掉了），所以我们可以考虑记下差分数组每个历史版本，对每个位置划分颜色段，这样就没有细节了，但由于这个数组需要 $2000^3bit$ 也就是 $10^9$ 字节，是开不下的。

所以我们需要充分发扬人类智慧，我们可以对每个位置跑 $n$ 遍 $q$ 个询问，由于每个位置的差分数组只关心原数组的两个位置，修改的时候我们可以只维护这两个位置，然后处理立这一个位置的修改，这样我们可以用只有不到 $2$ 倍且不在瓶颈上的常数消灭掉整个程序细节最多的地方，可以发现这是一个减少程序里加减 $O(1)$ 的细节的一个比较通用的方法。

为防止因火车头导致无法过审，这里只放核心程序。

```cpp
unsigned n,m,q;
struct bint{ull a[32];il bint(){cle(a);;}
	il bool operator[](int x){return (a[x>>6]>>(63ull^(ull)(x&63ull)))&1ull;}
	void set(int x){a[x>>6]|=1ull<<(63ull^(x&63ull));}
	il bint&operator=(bint b){memcpy(a,b.a,sizeof a);return *this;}
	il bool operator==(bint b){return !memcmp(a,b.a,sizeof a);}
	il bint operator^(bint b){bint c=b;for(int i=0;i<32;++i)c.a[i]^=a[i];return c;}
	il bool operator<(bint b){for(int i=0;i<32;++i)if(a[i]^b.a[i])return a[i]<b.a[i];return 0;}
	void print(){for(int i=0;i<m;++i)pu((*this)[i]|48);pu(10);}
	void input(string s){for(int i=0;i<m;++i)if(s[i]&1)set(i);}
}a[N],b[N],d[N];unsigned tim[N];
struct base{bint b[N];bint c;
	void ins(bint x){for(int i=0;i<m;++i)if(x[i]){if(!c[i]){b[i]=x;c.set(i);break;}x=x^b[i];}}
	il bint qry(){bint ans;for(int i=0;i<m;++i)if(c[i]&&ans<(b[i]^ans))ans=ans^b[i];return ans;}
	void clear(){for(int i=0;i<m;++i)b[i]=bint();c=bint();}
}_;struct Q{unsigned op,l,r;bint x;}c[N];
namespace seg{vector<bint>t[N<<2];unsigned x,y;bint z;bint out;
	#define ls o<<1
	#define rs ls|1
	#define in x<=l&&y>=r
	#define ot y<l ||x >r
	void dpdate(cit o,cit l,cit r){if(in){t[o]+=z;return;}if(ot)return;cit $=l+r>>1;dpdate(ls,l,$),dpdate(rs,$+1,r);}
	void ins(cit l,cit r,bint _){z=_;x=l,y=r;dpdate(1,1,q+1);}
	void dfs(cit o,cit l,cit r){cit $=l+r>>1;for(bint i:t[o])_.ins(i);
		if(l==r){if(out[l])_.qry().print();return;}base pre=_;
		dfs(ls,l,$),_=pre,dfs(rs,$+1,r),_=pre;}
}

void init(){cin>>n>>m>>q;
	for(int i=1;i<=n;++i){string s;cin>>s;a[i].input(s);}
	for(int i=1;i<=n;++i)b[i]=a[i]^a[i-1];
}void solve(){init();
    for(int op,l,r,t=1;t<=q;++t){cin>>op;
		if((--op)^2){string s;bint x;cin>>l>>r>>s;x.input(s);c[t]=Q{op,l,r,x};}
		else seg::out.set(t+1);
	}for(int i=1;i<=n;++i){bint ai=a[i],ai1=a[i-1];d[1]=b[i];
		for(int t=1;t<=q;d[++t]=a[i]^a[i-1])if(c[t].op^2){cit l=c[t].l,r=c[t].r;if(r<i-1||l>i)continue;
			for(int j=max(i-1,l);j<=min(i,r);++j)a[j]=c[t].op?c[t].x:a[j]^c[t].x;
		}for(int l=1,r=0;l<=q+1;seg::ins(l,r,d[l]),l=r+1)while(d[r+1]==d[l]&&r<=q)++r;
		a[i]=ai,a[i-1]=ai1;}seg::dfs(1,1,q+1);
}signed main(){open;int t=1;//cin>>t;
	while(t--)solve();}

```
