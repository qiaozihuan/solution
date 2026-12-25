省流：[这个](https://www.luogu.com.cn/article/98lce7wf)的更好的实现方法

这段部分直接截取[这篇文章](https://www.luogu.com.cn/article/8568bk95)。

以下内容和[这篇文章](https://www.luogu.com.cn/article/0mys9qkh)有交集，您可以参考阅读。
::::info[问题 1]{open}
给定一个长度为 $n$ 数列和 $m$ 个操作，每个操作给出 $l,r,s,d$，表示求 $[l,r]$ 的和，并把 $[l,r]$ 替换为首项为 $s$，公差为 $d$ 的等差数列。

$n,m\le10^6$，强制使用珂朵莉树（
:::success[解法]
因为每个操作都还是区间覆盖，所以理论上可以 ODT。在之前的文章中，ODT 每个节点的信息都是简单的，现在一个节点需要表示一段等差数列，需要维护 ODT 必要的 $l,r$，还有等差数列要的首项、公差。

其他操作和普通珂树大差不差，比较难写的是 `split`，稍微推下公式也好做。
:::
::::
:::::info[问题 2]{open}
已知一个长度为 $n$ 的数列 $\{a_i\}$，你需要进行下面两种操作一共 $m$ 次：

1. 将某区间每一个数加上 $k$。
2. 求出某区间每一个数的和。

$n,m\le10^5$，强制使用珂朵莉树（
::::info[Hint 1]
如果原数组为全零的，使用珂朵莉树暴力修改并查询 $x$ 次的时间复杂度是多少？
:::success[解答]
修改+查询 $x$ 次后会有 $O(x)$ 段，时间复杂度是 $O(x^2+x\log x)$ 的。
:::
::::
::::info[Hint 2]
如何把这题的数组转为全零的（换句话说，是否可以 $O(n)$ 预处理，然后 $O(1)$ 查找区间和？）
:::success[解答]
前缀和。
:::
::::
::::info[Hint 3]
你学过的什么技巧可以平衡时间复杂度？
:::success[解答]
定期重构。
:::
::::
::::success[解法]
首先建议你先看一遍所有 Hint。

回顾：根据 Hint2 的解法，可以在 $O(n)$ 的时间内重构数组。

又根据 Hint1，可以 $O(x^2+x\log x)$ 的解决连续 $x$ 个操作。

考虑定期重构，每 $B$ 个操作重构一次，则时间复杂度是：

$$
O(\frac{n}{B}(B^2+B\log B)+\frac{n^2}{B})
$$

当 $B=\sqrt{n}$ 时有最优时间复杂度 $O((n+\log n)\sqrt{n})$。

当然，都询问分块了不用珂朵莉树维护也行。
:::info[code]
```cpp
namespace Chtholly{
	struct node{
		int l,r;
		mutable int v;
		friend bool operator<(node a,node b){
			return a.l<b.l;
		}
		node(int L,int R=0,int V=0):l(L),r(R),v(V){}
	};set<node>s;
	int sum[100005];
	int a[100005];
	inline auto split(int x){
		auto it=s.lower_bound(node(x));
		if(it->l==x)return it;
		auto tmp=*(--it);s.erase(it);
		s.insert(node(tmp.l,x-1,tmp.v));
		return s.insert(node(x,tmp.r,tmp.v)).first;
	}
	inline void add(int l,int r,int v){
		auto itr=split(r+1);
		for(auto it=split(l);it!=itr;++it)
			it->v+=v;
	}
	inline void query(int l,int r){
		int ans=sum[r]-sum[l-1];
		auto itr=split(r+1);
		for(auto it=split(l);it!=itr;++it)
			ans+=it->v*(it->r-it->l+1);
		out<<ans<<"\n";
	}
	int n,m;
	void reset(){
		for(auto i:s)for(int j=i.l;j<=i.r;j++)a[j]+=i.v;
		for(int i=1;i<=n;i++)sum[i]=sum[i-1]+a[i];
		s.clear();s.insert(node(0,n+1));
	}
	const int len=300;
	void main(){
		in>>n>>m;
		for(int i=1;i<=n;i++)in>>a[i];
		reset();
		for(;m--;){
			int opt,l,r;in>>opt>>l>>r;
			if(opt-1)query(l,r);
			else{
				int v;in>>v;
				add(l,r,v);
			}
			if(m%len==0)reset();
		}
	}
}
```
[提交记录](https://www.luogu.com.cn/record/246932851)
:::
::::
:::::

珂朵莉树维护维护区间每个数下标的**映射**（注意不是对映的值）

::::info[细说映射]
维护长度为 $n$ 映射数组 $\text{p}$，是一个 $1\sim n$ 的排列，表示 $a_i=\text{tmp}_{\text{p}_{i}}$，$\text{tmp}$ 表示原来的数组，$\text{a}$ 表示映射后的结果。
::::

下面思考如何表示一个映射：

未进行操作世的映射数组是 $1,2,3,\dots,n$。每次操作会翻转一段区间，就是变成类似 $1,2,3,6,5,4,7,8,9$ 的东西，观察到最开始的映射数组是 $1\sim n$，公差为 $1$ 的等差数列，翻转后也只是将一段取出来，依次翻转（公差 $d\rightarrow-d$），最后操作的结果也只是段数增加了 $O(1)$（最多为 $3$）段的等差数列拼在一起的数列。

所以可以考虑用多段公差为 $-1/1$ 的等差数列表示映射数组，那么要记录的信息有：区间左端点 `l`，区间右端点 `r`，等差数列首项 `f`，公差 `d`，~~项数~~（可以使用 `r-l+1` 算出来）。

设从初始状态进行了 $x$ 次操作，则这 $x$ 次操作的总时间复杂度是 $O(x^2+x\log x)$。

维护映射的好处是可以重构数组，每次重构的时间复杂度是 $O(n)$，再设 $B$ 为重构间隔，则总时间复杂度为：

$$
O(\frac{n^2}{B}+(\frac{n}{B})^3+(\frac{n}{B})^2\log\frac{n}{B})
$$

化简得：

$$
O(\frac{n^2}{B}+(\frac{n}{B})^3)
$$

当 

$$\frac{n^2}{B}=(\frac{n}{B})^3,B=n^{0.5}$$

时有最优时间复杂度

$$O(n^{1.5})$$

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#ifdef __linux__
#define gc getchar_unlocked
#define pc putchar_unlocked
#else
#define gc getchar
#define pc putchar
#define __int128 __int128_t
#endif
template<typename T>  inline void read(T&a){a=0;char ch=gc();bool ok=0;for(;ch<'0'||ch>'9';)ok^=(ch=='-'),ch=gc();for(;ch>='0'&&ch<='9';)a=(a<<1)+(a<<3)+(ch^48),ch=gc();if(ok)a=-a;}
template<typename T>  inline void write(T a){if(a==0){pc('0');return;}static char ch[10];int till=0;if(a<0){pc('-');for(;a;)ch[till++]=-(a%10),a/=10;}else for(;a;)ch[till++]=a%10,a/=10;for(;till;)pc(ch[--till]^48);}

namespace MYcode{
	struct node{
		int l,r,f,d;
		node(int L,int R=0,int F=0,int D=0):l(L),r(R),f(F),d(D){};
		inline friend bool operator<(node a,node b){return a.l<b.l;}
	};
	set<node>s;
	int a[100005],tmp[100005];
	inline set<node>::iterator split(int x){
		set<node>::iterator it=s.lower_bound(node(x));
		if(it!=s.end()&&it->l==x)return it;
		--it;if(it->r<x)return s.end();
		node tmp=*it;s.erase(it);
		s.insert(node(tmp.l,x-1,tmp.f,tmp.d));
		return s.insert(node(x,tmp.r,
				tmp.f+(x-tmp.l)*tmp.d,tmp.d)).first;
	}
    void main(){
		int n,m;read(n);read(m);
		s.insert(node(1,n,1,1));
		for(int i=1;i<=n;i++)a[i]=i;
		int B=sqrt(n)*0.12;//微调块长
		int cnt=0;
		for(;m--;){
			++cnt;
			if(cnt>=B){
				cnt-=B;
				for(int i=1;i<=n;i++)tmp[i]=a[i];
				for(set<node>::iterator it=s.begin();it!=s.end();++it){
					node i=*it;
					for(;i.l<=i.r;++i.l,i.f+=i.d)
						a[i.l]=tmp[i.f];
				}
				s.clear();s.insert(node(1,n,1,1));
			}
			int l,r;read(l);read(r);
			set<node>::iterator itr=split(r+1),itl=split(l);
            vector<node>e;
			for(set<node>::iterator it=itl;it!=itr;++it){
				e.push_back(node(r-it->r+l,r-it->l+l,it->f+(it->r-it->l)*it->d,-it->d));
			}
			s.erase(itl,itr);
			for(int i=0;i<e.size();i++)s.insert(e[i]);
		}
		for(set<node>::iterator it=s.begin();it!=s.end();++it){
			node i=*it;
			for(;i.l<=i.r;++i.l,i.f+=i.d)
				tmp[i.l]=a[i.f];
		}
		for(int i=1;i<=n;i++){write(tmp[i]);pc(' ');}
    }
}
signed main(){
	MYcode::main();
	return 0;
}
```
::::

目前最优解也是珂朵莉树，但是我人傻常数大，只拿下 rk3（尽力了。

下面考虑对这个代码进行卡常：

1. 容易想到的是，`d` 只有 $-1/1$ 两种取值，可以将 `d` 变为 `bool` 形表示 $[d=1]$，[提交记录](https://www.luogu.com.cn/record/255942736)
2. 这段代码：
```cpp
for(set<node>::iterator it=s.begin();it!=s.end();++it){
	node i=*it;
	for(;i.l<=i.r;++i.l,i.f+=i.d)
		a[i.l]=tmp[i.f];
}
```
显然效率低下，考虑对 `d` 分讨，如果是 $1$，用 `memcpy` 复制走就行。

如果 `d` 是 $-1$，则循环展开（建议 $8$ 个一展开）。

[优化后提交记录](https://www.luogu.com.cn/record/255957669)

3. 重头戏，因为重构得频繁，所以 `set` 优势不明显，考虑换用 `vector`，缺点是每次插入 $O(n)$，优点是常数极小，且支持随机访问。如果你上去就改（而且传回下标）的话，会发现 [RE](https://www.luogu.com.cn/record/255967012) 了，要先 `split(l)` 再 `split(r+1)` 理由我写在[这个贴子](https://www.luogu.com.cn/discuss/1225087)里了。

最后代码：

::::info[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define gc getchar_unlocked
#define pc putchar_unlocked
template<typename T>  inline void read(T&a){a=0;char ch=gc();for(;ch<'0'||ch>'9';)ch=gc();for(;ch>='0'&&ch<='9';)a=(a<<1)+(a<<3)+(ch^48),ch=gc();}
template<typename T>  inline void write(T a){static char ch[10];int till=0;if(a<0){pc('-');for(;a;)ch[till++]=-(a%10),a/=10;}else for(;a;)ch[till++]=a%10,a/=10;for(;till;)pc(ch[--till]^48);}
struct node{
	int l,r,f;bool d;
};
vector<node>s;
int a[100005],tmp[100005];
inline int split(int x) {
    int i=lower_bound(s.begin(),s.end(),x,[](const node&a,int v){return a.l<v;})-s.begin();
    if(i<s.size()&&s[i].l==x)return i;
    node t=s[--i];s[i].r=x-1;
    s.insert(s.begin()+i+1,{x,t.r,t.f+(x-t.l)*(t.d?1:-1),t.d});
    return i+1;
}
int main(){
	int n,m;read(n);read(m);
	s.push_back({1,n,1,1});
	for(int i=1;i<=n;i++)a[i]=i;
    int cnt=0;
	for(;m--;){
		if(++cnt>=100){
            cnt=0;
            memcpy(tmp+1,a+1,n<<2);
			for(auto i:s){
                if(i.d){
                    memcpy(a+i.l,tmp+i.f,i.r-i.l+1<<2);
                }else{
                    int len=i.r-i.l+1,k=(len>>3)<<3;
                    for(int j=0;j<k;j+=8)
                        a[j+i.l  ]=tmp[i.f-j  ],
                        a[j+i.l+1]=tmp[i.f-j-1],
                        a[j+i.l+2]=tmp[i.f-j-2],
                        a[j+i.l+3]=tmp[i.f-j-3],
                        a[j+i.l+4]=tmp[i.f-j-4],
                        a[j+i.l+5]=tmp[i.f-j-5],
                        a[j+i.l+6]=tmp[i.f-j-6],
                        a[j+i.l+7]=tmp[i.f-j-7];
                    for(int j=k;j<len;j++)a[j+i.l]=tmp[i.f-j];
                }
			}
			s.clear();s.push_back({1,n,1,1});
		}
		int l,r;read(l);read(r);
		int itl=split(l),itr=(r==n?(int)s.size():split(r+1));
		for(int i=itl;i<itr;i++){
            s[i]={r-s[i].r+l,r-s[i].l+l,s[i].f+(s[i].r-s[i].l)*(s[i].d?1:-1),!s[i].d};
        }
        reverse(s.begin()+itl,s.begin()+itr);
	}
	for(auto i:s){
        if(i.d){
            memcpy(tmp+i.l,a+i.f,i.r-i.l+1<<2);
        }else{
            int len=i.r-i.l+1,k=(len>>3)<<3;
            for(int j=0;j<k;j+=8)
                tmp[j+i.l  ]=a[i.f-j  ],
                tmp[j+i.l+1]=a[i.f-j-1],
                tmp[j+i.l+2]=a[i.f-j-2],
                tmp[j+i.l+3]=a[i.f-j-3],
                tmp[j+i.l+4]=a[i.f-j-4],
                tmp[j+i.l+5]=a[i.f-j-5],
                tmp[j+i.l+6]=a[i.f-j-6],
                tmp[j+i.l+7]=a[i.f-j-7];
            for(int j=k;j<len;j++)tmp[j+i.l]=a[i.f-j];
        }
	}
	for(int i=1;i<=n;i++){write(tmp[i]);pc(' ');}
    return 0;
}
```

以后叉题解的时候请以第一个代码为准。
::::

[提交记录](https://www.luogu.com.cn/record/255980811)
