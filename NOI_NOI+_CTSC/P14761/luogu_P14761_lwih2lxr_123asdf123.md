:::info[为什么操作后一定是合法的]
把 $\texttt{(}$ 视为 $1$，$\texttt{)}$ 视为 $-1$，则括号序列合法等价于前缀和不小于 $0$ 的同时总和等于 $0$。

因为每次左右括号各插一个，所以总和不变；因为左括号在右括号前面插，所以前缀和也不会小于 $0$。
:::

注意到加了两个括号后会把序列分成三段，这里记为 $A,B,C$。

此时括号的原匹配关系就被分为了 6 种情况：$A,B,C$ 内部匹配、$AB,BC$ 匹配、$AC$ 匹配。

可以证明，变更的即为所有的 $AB$ 匹配和 $BC$ 匹配。

:::info[证明]{open}
> 一个合法括号序列中，一个括号是另一个括号所匹配的括号，当且仅当两个括号之间是一个合法的括号序列，且两个括号方向相反。可以证明，一个括号所匹配的括号是唯一的。

因此看匹配是否变化可以看成“两括号之间的小字符串操作后是否不再合法”。

$A,B,C$ 内部的匹配根本不受新添括号的影响。$AC$ 匹配又根据上面“为什么操作后一定是合法的”可得知在此之后仍然匹配。

$AB$ 匹配和 $BC$ 匹配因为中间只多加了一个括号，字符串长度都变成奇数了，显然就不可能再匹配上了。
:::

平衡树维护 $B$ 区间内未匹配的左右括号数量即可，因为这些括号不是在内部匹配就是形成 $AB$ 匹配或 $BC$ 匹配。答案即为未匹配的左右括号数量的**两倍**。

如果像我一样~~不会~~不想写平衡树可以考虑先离线预处理出每次操作最终的下标，然后平衡树就可以换成线段树了。

:::success[代码]
```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
namespace estidi{
	const int mn=200003;
	struct seg{
		int l,r;
	}a[mn];
	struct seg_t{
		int l,r,sum,lb,rb;
	}t[mn*8];
	void pushup(int x){
		t[x].sum=t[x*2].sum+t[x*2+1].sum;
		if(t[x*2].rb<=t[x*2+1].lb){
			t[x].lb=t[x*2].lb+t[x*2+1].lb-t[x*2].rb;
			t[x].rb=t[x*2+1].rb;
		}
		else{
			t[x].lb=t[x*2].lb;
			t[x].rb=t[x*2+1].rb+t[x*2].rb-t[x*2+1].lb;
		}
	}
	pair<int,int>pushup(pair<int,int>a,pair<int,int>b){
		pair<int,int>ans;
		if(a.second<=b.first){
			ans.first=a.first+b.first-a.second;
			ans.second=b.second;
		}
		else{
			ans.first=a.first;
			ans.second=b.second+a.second-b.first;
		}
		return ans;
	}
	void build(int l,int r,int x){
		t[x].l=l;
		t[x].r=r;
		if(l<r){
			int mid=(l+r)>>1;
			build(l,mid,x*2);
			build(mid+1,r,x*2+1);
			pushup(x);
		}
		else{
			t[x].sum=1;
			t[x].lb=0;
			t[x].rb=0;
		}
	}
	int ask(int p,int x){
		if(t[x].l==t[x].r)
			return t[x].l;
		if(t[x*2].sum>=p)
			return ask(p,x*2);
		return ask(p-t[x*2].sum,x*2+1);
	}
	void add(int p,int x){
		if(t[x].l>p||t[x].r<p)
			return;
		if(t[x].l==t[x].r){
			t[x].sum=0;
			return;
		}
		add(p,x*2);
		add(p,x*2+1);
		pushup(x);
	}
	pair<int,int>ask(int l,int r,int x){
		if(t[x].l>r||t[x].r<l)
			return {0,0};
		if(l<=t[x].l&&t[x].r<=r)
			return {t[x].lb,t[x].rb};
		return pushup(ask(l,r,x*2),ask(l,r,x*2+1));
	}
	void add(int p,bool isl,int x){
		if(t[x].l>p||t[x].r<p)
			return;
		if(t[x].l==t[x].r){
			t[x].lb=!isl;
			t[x].rb=isl;
			return;
		}
		add(p,isl,x*2);
		add(p,isl,x*2+1);
		pushup(x);
	}
	int main(){
		int n;
		scanf("%d",&n);
		for(int i=1;i<=n;i++){
			scanf("%d%d",&a[i].l,&a[i].r);
			a[i].l++;
			a[i].r++;
		}
		build(1,2*n,1);
		for(int i=n;i>=1;i--){
			a[i].l=ask(a[i].l,1);
			add(a[i].l,1);
			a[i].r=ask(a[i].r,1);
			add(a[i].r,1);
		}
//		for(int i=1;i<=n;i++)
//			cerr<<a[i].l<<" "<<a[i].r<<endl;
		for(int i=1;i<=n;i++){
			pair<int,int>ans=ask(a[i].l,a[i].r,1);
			printf("%d\n",(ans.first+ans.second)*2);
			add(a[i].l,1,1);
			add(a[i].r,0,1);
		}
		return 0;
	}
}
int main(){
//	freopen("bracket.in","r",stdin);
//	freopen("bracket.out","w",stdout);
	estidi::main();
	return 0;
}
```
:::
