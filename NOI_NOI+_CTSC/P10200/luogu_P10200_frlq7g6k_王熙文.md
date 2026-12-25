提供一种神秘思路。

## 思路

钦定 $k_1 \ge k_2$。考虑对每个数 $a_i$ 取出 $k_1$ 的最高位之上（不包含最高位）的数 $b_i$。那么如果 $b_i \not=b_j$，则一定有 $a_i \oplus a_j \ge k_1 \ge k_2$。还可以发现，对于 $b_i$ 相同的数，选进第一个集合的个数 $\le 2$。因为如果超过两个，在 $k_1$ 的最高位一定存在两个相同的数。这样我们只需要对 $b_i$ 相同的分别解决。

这时候已经有一个多项式复杂度的做法了，直接枚举进第一个集合的元素，然后暴力判断。

仿照上面的思路，将每个数 $a_i$ 取出 $k_2$ 的最高位之上的数 $c_i$。还是将 $c_i$ 相同的放到一个集合，这样形成了若干个集合 $S_1,S_2,\cdots$。发现如果有一个集合的大小大于 $4$，则这个集合无法分出两个小于等于 $2$ 的子集，无解。这个特判对接下来的复杂度做了保证。考虑对集合不满足任意两个数大于等于 $k_2$ 的个数进行分讨，设其为 $cnt$。如果 $cnt >2$，则选到第一个集合的元素个数一定 $>2$，无解。否则，设 $fir,sec$ 分别表示第一个、第二个集合不满足条件（如果没有就是 $0$）。接下来对 $cnt$ 进行分讨。

* $cnt=0$：此时取任意子集都满足第二个集合的条件，现在只需要计算选出两个数使得异或 $\ge k_1$ 的个数即可。这个问题可以使用 01 Trie 树解决。将所有数插入 Trie 树。查询时，从大到小遍历二进制位。设查询数的当前位位 $nowx$。对 $k_1$ 的当前位 $nowk$ 进行分讨。如果 $nowk=1$，则第二个数的当前位必须与 $nowx$ 不同；否则，如果第二个数的当前位与 $nowx$ 不同，则一定满足条件，可以直接将子树大小加进答案里，否则，需要继续枚举下面的位。

* $cnt \not=0$：因为集合大小 $\le 4$，所以可以暴力枚举这一个或两个集合中放进第一个集合的元素，并检查第一个集合和第二个集合是否都满足条件。如果只放进一个元素，则需要继续枚举另一个元素。

这样我们就得到了一个子问题的答案。将这些答案乘起来即为原问题的答案。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int mod=1e9+7;
int n,k1,k2;
int a[200010];
map<int,vector<int>> mp,mmp;
int tot; vector<int> vvec[200010];
struct Trie
{
	int tot=0,son[13000010][2],siz[13000010];
	void insert(int x,int f)
	{
		int now=0;
		for(int i=60; i>=0; --i)
		{
			int nowx=(x>>i&1);
			if(son[now][nowx]==0) son[now][nowx]=++tot;
			now=son[now][nowx],siz[now]+=f;
		}
	}
	int query(int x)
	{
		int ans=0,now=0;
		for(int i=60; i>=0; --i)
		{
			int nowx=(x>>i&1),nowk=(k1>>i&1);
			if(nowk==1) now=son[now][nowx^1];
			else ans+=siz[son[now][nowx^1]],now=son[now][nowx];
			if(now==0) return ans;
		}
		ans+=siz[now];
		return ans;
	}
} trie;
signed main()
{
	ios::sync_with_stdio(false),cin.tie(0);
	cin>>n>>k1>>k2;
	if(k1<k2) swap(k1,k2);
	int ax1=__lg(k1),ax2=__lg(k2);
	for(int i=1; i<=n; ++i) cin>>a[i],mp[a[i]>>ax1+1].push_back(a[i]);
	int ans=1;
	bool all1=1,all2=1;
	for(pair<int,vector<int>> tmp:mp)
	{
		vector<int> vec=tmp.second;
		all1&=(vec.size()==1 || (vec.size()==2 && (vec[0]^vec[1])>=k1));
		mmp.clear();
		for(int i:vec) mmp[i>>ax2+1].push_back(i);
		bool flag=1;
		int fir=0,sec=0;
		tot=0;
		for(pair<int,vector<int>> ttmp:mmp)
		{
			vvec[++tot]=ttmp.second;
			all2&=(vvec[tot].size()==1 || (vvec[tot].size()==2 && (vvec[tot][0]^vvec[tot][1])>=k2));
			if(vvec[tot].size()>4) return cout<<0,0;
			if(vvec[tot].size()>2 || (vvec[tot].size()==2 && (vvec[tot][0]^vvec[tot][1])<k2))
			{
				if(fir==0) fir=tot;
				else if(sec==0) sec=tot;
				else return cout<<0,0;
			}
		}
		int nowans=0;
		if(fir==0)
		{
			for(int i:vec) trie.insert(i,1);
			for(int i:vec) nowans+=trie.query(i);
			nowans/=2;
			nowans+=vec.size()+1;
			for(int i:vec) trie.insert(i,-1);
		}
		else if(sec==0)
		{
			map<int,bool> vis;
			for(int i:vvec[fir]) vis[i]=1;
			map<int,bool> vvis;
			for(int i:vvec[fir])
			{
				vvis[i]=1;
				bool flag=1;
				for(int j:vvec[fir])
				{
					if(j==i) continue;
					for(int k:vvec[fir]) if(k!=i && k!=j) flag&=(j^k)>=k2;
				}
				if(flag)
				{
					++nowans;
					for(int j:vec) if(!vis[j]) nowans+=(i^j)>=k1;
				}
				for(int j:vvec[fir])
				{
					if(vvis[j] || (i^j)<k1) continue;
					bool flag=1;
					for(int k:vvec[fir])
					{
						if(k==i || k==j) continue;
						for(int l:vvec[fir])
						{
							if(l!=i && l!=j && l!=k) flag&=(k^l)>=k2;
						}
					}
					nowans+=flag;
				}
			}
		}
		else
		{
			for(int i:vvec[fir])
			{
				bool flag=1;
				for(int j:vvec[fir])
				{
					if(j==i) continue;
					for(int k:vvec[fir]) if(k!=i && k!=j) flag&=(j^k)>=k2;
				}
				if(!flag) break;
				for(int j:vvec[sec])
				{
					if((i^j)<k1) continue;
					bool flag=1;
					for(int k:vvec[sec])
					{
						if(k==j) continue;
						for(int l:vvec[sec]) if(l!=j && l!=k) flag&=(k^l)>=k2;
					}
					nowans+=flag;
				}
			}
		}
		ans=ans*(nowans%mod)%mod;
	}
	cout<<(ans-all1-all2+mod)%mod;
	return 0;
}
```
