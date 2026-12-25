### 题意

岛村有一个长为 $n$ 的序列 $A$，现在她给出 $m$ 次询问：给定 $l,r,a,b$，求 $\displaystyle \sum_{i=l}^{r-1}[\lfloor \frac{A_i+a}{b} \rfloor=\lfloor \frac{A_{i+1}+a}{b} \rfloor]$。

### 思路

为了帮助女孩子们搞百合，你开始解决岛村的问题。

你发现 $\displaystyle \lfloor \frac{x+a}{b} \rfloor=\lfloor \frac{x}{b} \rfloor+\lfloor \frac{a}{b} \rfloor+[x \bmod b +a \bmod b \ge b]$，这个转化很显然。为了快速计算对于每个 $b$，$a$ 什么时候能造成贡献，你令 $a \leftarrow a \bmod b$，这对答案没有影响。

你考虑两个数 $x,y$ 什么时候满足条件，于是你发现原本的式子可以转化为 

$$\displaystyle
\lfloor \frac{x}{b} \rfloor+[x \bmod b +a  \ge b]=\lfloor \frac{y}{b} \rfloor+[y \bmod b +a \ge b]
$$

令 $g(x)=[x \bmod b +a \ge b]$。由于 $g(x),g(y) \in \{0,1\}$，所以 $\displaystyle
|\lfloor \frac{x}{b} \rfloor-\lfloor \frac{y}{b} \rfloor| \in \{0,1\}$。为了化简情况，你令 $x$ 为 $x,y$ 中 $\bmod \ b$ 较大的一项，并开始分类讨论。

- $\displaystyle \lfloor \frac{x}{b} \rfloor=\lfloor \frac{y}{b} \rfloor$，此时 $g(x)=g(y)$，若 $g(x)=g(y)=0$，则有 $a < b-x \bmod b \land a < b-y \bmod b$，即 $a \in [0,b-y \bmod b)$；同理，若 $g(x)=g(y)=1$，可以得到 $a \in [b-x \bmod b,b)$。整合上述两种情况，你得到 $a \in [0,b-y \bmod b) \cup [b-x \bmod b,b)$。
- $\displaystyle \lfloor \frac{x}{b} \rfloor=\lfloor \frac{y}{b} \rfloor+1$，此时 $g(x)=1,g(y)=0$，则有 $a < b-x \bmod b \land a \ge b-y \bmod b$，即 $a \in [b-y \bmod b,b-x \bmod b)$。
- $\displaystyle \lfloor \frac{x}{b} \rfloor+1=\lfloor \frac{y}{b} \rfloor$，和上一种情况同理，但是你发现这种情况的不等式是矛盾的，因此不做考虑。

你发现对于 $i$，如果对于每一个 $b$ 都考虑哪些 $a$ 会造成贡献，那么时间和空间都不是很优秀。

你有些烦了，但为了看百合，你还是静下心来思考如何优化。

于是你发现分块是不错的选择，统计第 $i$ 块内的每一个位置，对于每个 $b$ 有哪些 $a \in [0,b)$ 会满足条件，记为 $cnt_{i,b,a}$，对于散块直接暴力，对于整块则直接查询 $cnt_{i,b,a}$ 即可。这样空间复杂度就被压到了 $O(b^2 \sqrt n)$。

你发现对于当前的一个位置和 $b$，满足条件的 $a$ 在 $O(1)$ 个区间上，因此你把区间加改为差分，这样统计第 $i$ 块中的每个 $b$ 的 $cnt_{i,b,a}$ 的时间就是 $O(\sqrt n+b)$，预处理的总时间复杂度就是 $O(nb+b^2 \sqrt n)$。总时间复杂度就是 $O(nb+b^2 \sqrt n+m \sqrt n)$。

你认为代码应该也比较好写，于是试着写了一发，发现 MLE 了。你发现 $cnt$ 占了空间的大头，但是它的数值并不会超过 $\sqrt n$，于是你把它改为了 `short` 类型。再次提交，它就通过了。

::::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1e5+5,B=325,V=505;

namespace Block{
	int len,a[N];
	int blen,tot,L[B],R[B],in[N];
	short cnt[B][V][V];

	void init(int _len,int *_a){
		len=_len-1;
		blen=sqrt(len);
		for(int i=1;i<=_len;i++)
			a[i]=_a[i];
		while(R[tot]<len){
			tot++;
			L[tot]=R[tot-1]+1;
			R[tot]=R[tot-1]+blen;
			if(R[tot]>=len)R[tot]=len;
			for(int b=1;b<=500;b++){
				for(int i=L[tot];i<=R[tot];i++){
					int x=a[i],y=a[i+1];
					if(x%b>y%b)swap(x,y);
					if(x/b==y/b)
						cnt[tot][b][b-x%b]++,cnt[tot][b][0]++,cnt[tot][b][b-y%b]--;
					else if(x/b==y/b+1)
						cnt[tot][b][b-y%b]++,cnt[tot][b][b-x%b]--;
				}
				for(int i=1;i<b;i++)
					cnt[tot][b][i]+=cnt[tot][b][i-1];
			}
			for(int i=L[tot];i<=R[tot];i++)
				in[i]=tot;
		}
	}

	inline int query(int l,int r,int v,int b){
		int p=in[l],q=in[r],res=0;
		if(q-p<=1){
			for(int i=l;i<=r;i++)
				res+=((a[i]+v)/b==(a[i+1]+v)/b);
			return res;
		}
		for(int i=l;i<=R[p];i++)
			res+=((a[i]+v)/b==(a[i+1]+v)/b);
		for(int i=L[q];i<=r;i++)
			res+=((a[i]+v)/b==(a[i+1]+v)/b);
		for(int i=p+1;i<=q-1;i++)
			res+=cnt[i][b][v];
		return res;
	}
}

int n,m,lst,a[N];

int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	Block::init(n,a);
	while(m--){
		int l,r,v,b;
		cin>>l>>r>>v>>b;
		l^=lst;r^=lst;v^=lst;b^=lst;
		cout<<(lst=Block::query(l,r-1,v%b,b))<<'\n';
	}
	return 0;
}
```
::::

乒乓球的碰撞声仍然在空旷的体育馆 2 楼回响。
