显然有一个 $O(n\log n)$ 次操作的方法就是每次试图把 1 扔到最前面。如此进行一个类似选择排序的东西。这个过程大概就是我们根据 $p$ 的奇偶性操作 $[1,p]$ 或者 $[2,p]$ 就就能把 $p$ 这个数变到 $\lceil \frac{p}{2}\rceil$。如此我们花 $O(\log (p-v))$ 的代价就能归位一个数。

然后构造题遇到瓶颈的一个一般做法是倒过来做。虽然我看题解之前也不知道为什么要编出来这么个做法。总之在倒过来后我们发现操作变成了把一个子段先扔进偶数位再扔进奇数位。于是我们发现操作 $[1,2p]$ 就能把 $p$ 扔到 $2p$ 处。同理操作 $[2p-q+1,q]$ 就能把 $p$ 扔到 $q$。于是花 $O(\log v-\log p)$ 的代价就能归位一个数。

可以发现两者之间的代价发生了如此的区别。这导致第二种做法的期望复杂度变成了 $O(n)$。

:::info[证明]

$\log v-\log p=\log \frac{v}{p}$

那么我们有 $E(\log v-\log p)=\frac{1}{v}\sum_{i=1}^v\log\frac{v}{i}$ 根据[这篇文章](https://www.luogu.com.cn/article/39a3svcv) 是 $O(1)$ 的。那么总复杂度就是 $O(n)$。

:::

然后我们考虑怎么打乱他。一个方法是注意到这东西本质选个区间洗牌。于是有一个现成的结论是这样的随机区间洗牌 $\frac{3}{2}\log_2 n$ 次后就可以认为他是均匀随机了。这也是代码中 52 的来源（当然你也可以认为是去掉大小王之后的扑克牌数量（雾））。

证明：自行搜索 Bayer-Diaconis 洗牌定理。可以问 AI。

[Link.](https://www.luogu.com.cn/record/303230377)

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=3e3+10,M=2e5+10;
mt19937 rnd(time(0));
int n,a[N],p[N];
vector<pair<int,int>>output;
void func(int l,int r)
{
	output.push_back({l,r});
	vector<int>vec;int tot=0;
	for ( int i = l ; i <= r ; i++ )vec.push_back(p[i]);
	for ( int i = l+1 ; i <= r ; i+=2 )p[i]=vec[tot++];
	for ( int i = l ; i <= r ; i+=2 )p[i]=vec[tot++];
}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	freopen("thousand.in","r",stdin);
	freopen("thousand.out","w",stdout);
	cin >> n;
	for ( int i = 1 ; i <= n ; i++ )cin >> a[i];
	
	do{
		output.clear();
		for ( int i = 1 ; i <= n ; i++ )p[a[i]]=i;
		for ( int _ = 0 ; _ < 52 ; _++ )
		{
			int l=rnd()%n+1,r=rnd()%n+1;
			if(l>r)swap(l,r);
			func(l,r);
		}
		
		for ( int i = n ; i ; i-- )
		{
			if(p[i]==i)continue;
			int pos=i;while(p[pos]!=i)pos--;
			while(pos*2<=i)
			{
				func(1,pos*2);
				pos*=2;
			}
			if(pos!=i)func(pos*2-i+1,i);
		}
		
	}while(output.size()>8848);
	
	cout << output.size() << endl;reverse(output.begin(),output.end());
	for ( auto [l,r]:output )cout << l << " " << r << endl;
	return 0;
}


```
