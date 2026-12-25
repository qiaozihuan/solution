[题目](https://www.luogu.com.cn/problem/P8349)

### $n,q \leq 5000$

每次询问把两个序列取出来分别对序列 $ \left\{ b_i \right\}$ 和 $ \left\{ c_i \right\}$ 求前缀和为 $ \left\{ sb_i \right\} \left\{ sc_i \right\}$，每次即求 $\max\limits_{i>j,sc_i-sc_j=0}sb_i-sb_j$，拿桶从左到右扫一遍。

### $a$ 的取值不超过 $500$ 种

本题的关键点1，发现本质不同的询问只有 $500 \times 500=k^2$ 种，记 $cnt_i$ 为 $i$ 的出现次数，看似单次询问 $x \ y$ 为 $O(cnt_x+cnt_y)$ 最后被卡到 $O(k^2n)$，实际上复杂度均摊 $O(\sum\limits_{i=1}^k\sum\limits_{j=1}^kcnt_i+cnt_j)=O(\sum\limits_{i=1}^kk \times (cnt_i+cnt_j))=O(kn)$，可过。

### $n \leq 3 \times 10^5,q \leq 10^6$

结合以上两种做法，考虑根号分治。当 $cnt_x,cnt_y \leq B$ 时，用法1；$cnt_x,cnt_y>B$ 时，法2复杂度为 $O(\frac{n^2}{B})$；本题关键点2在于 $cnt_x \leq B,cnt_y>B$ 的情况，回到题目本身限制区间内两种数个数相等，$y$ 个数太多后很多区间本身便不合法了，所以可以对于每个 $x$，在左右两边与其它 $x$ 不重复的选两个（选两个是为了保留那些起分割作用的 $y$，防止最后答案取到原本不合法的区间）相近的 $y$，再扔到法1中复杂度依然是对的，可以用 set 实现。

代码不长，但常数很大。
```cpp
#include<iostream>
#include<cstring>
#include<algorithm>
#include<vector>
#include<unordered_map>
#include<set>
#include<cmath>
#define PII pair<int,int>
#define x first
#define y second

using namespace std;

typedef long long ll;

const int N=3e5+10;
const ll inf=0x7f7f7f7f7f7f7f7f;

int n,m,B,cnt[N],w[N];
vector<int> pos[N];
set<int> s[N];
unordered_map<int,ll> mp[N];

vector<PII> t;
ll buc[N<<1];
ll calc(vector<int>&a,vector<int>&b)
{
	vector<PII>().swap(t);
	buc[n]=0;
	ll res=-inf;
	for(auto i:a) t.push_back({i,1});
	for(auto i:b) t.push_back({i,-1});
	sort(t.begin(),t.end());
	int now=0;
	ll sum=0;
	for(auto i:t)
	{
		now+=i.y,sum+=w[i.x];
		res=max(res,sum-buc[now+n]);
		buc[now+n]=min(buc[now+n],sum);
	}
	now=0;
	for(auto i:t)
	{
		now+=i.y;
		buc[now+n]=inf;
	}
	return res;
}

vector<int> tmp;
bool add(int v,set<int>::iterator& it)
{
	if(abs(*it)!=1e9)
	{
		auto it0=it;
		it0++;
		tmp.push_back(*it);
		s[v].erase(it);
		it=it0;
		return true;
	}
	return false;
}
int main()
{
	memset(buc,0x7f,sizeof buc);
	scanf("%d%d",&n,&m);
	B=sqrt(n)+1;
	for(int i=1;i<=n;i++)
	{
		int k;
		scanf("%d",&k);
		pos[k].push_back(i);
		cnt[k]++;
	}
	for(int i=1;i<=n;i++)
	{
		if(cnt[i]>B)
		{
			s[i].insert(1e9),s[i].insert(-1e9);
			for(int j:pos[i])
				s[i].insert(j);
		}
	}
	for(int i=1;i<=n;i++) scanf("%d",&w[i]);
	while(m--)
	{
		int u,v;
		scanf("%d%d",&u,&v);
		if(cnt[u]>cnt[v]) swap(u,v);
		if(cnt[u]<=B&&cnt[v]<=B) printf("%lld\n",calc(pos[u],pos[v]));
		else if(cnt[u]>B&&cnt[v]>B)
		{
			if(mp[u].count(v)) printf("%lld\n",mp[u][v]);
			else printf("%lld\n",mp[u][v]=calc(pos[u],pos[v]));
		}
		else
		{
			vector<int>().swap(tmp);
			for(auto i:pos[u])
			{
				auto it=s[v].lower_bound(i);
				auto it0=it;
				if(add(v,--it0)) add(v,--it0);
				if(add(v,it)) add(v,it);
			}
			printf("%lld\n",calc(pos[u],tmp));
			for(auto i:tmp) s[v].insert(i);
		}
	}
	
	return 0;
}
```
