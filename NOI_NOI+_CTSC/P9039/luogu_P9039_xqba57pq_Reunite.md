省选前多写点题解攒 rp。

先判掉一些简单情况：初始全相同一定有解，初始颜色数量不够一定无解。那么剩下的就一定是至少要调整一步的情况了，我们发现，最后一步操作一定会产生两个同色相邻点，因此如果结束状态不存在同色相邻点也一定无解。

考虑链的情况，显然颜色段只能移动和伸缩，因此我们必须强制舍去开头异色的一段，剩下来初始和最终状态的颜色段开始一一对位匹配，如果初始颜色段不够了，那显然无解，否则容易调整有解。思考一下发现有无解只与初始和结束的颜色段数，以及首尾颜色段是否对位相同有关，扫一遍即可。

剩下来的情况，我们知道，一定有异色点，一定有度数 $\ge 3$ 的点，显然的，我们一定可以让这个多叉结构有异色点对，如果本来就异色不用管，否则强制让另一种颜色染色过来即可。

现在我们以这个度数 $\ge 3$ 的点 $u$ 为根，接下来说明此结构可以任意调整它每个儿子的颜色：要反转一个儿子颜色时，如果反转后仍然能满足该结构异色限制，显然不管，否则的话我们要把这个颜色保存起来，可以借用该点为跳板保存在另一个儿子上即可。这样我们就可以任意调整儿子的颜色了。

然后我们要说明，这样的情况时一定有解的，考虑直接推平构造每个点的颜色，利用上面的结论，从下往上一层一层的染色，每次调整就下放这一层需要的颜色，暴力染下去即可。这样就知道了，判完那些特殊情况之后，只要非链，只要有异色点，就一定有解了。复杂度 $O(n)$。

```cpp
#include <cstdio>
#include <cstring>
#include <algorithm>
#include <vector>
using namespace std;

int T,n;
char c[100005];
char s[100005];
bool vis[100005];
vector <int> g[100005];

inline void in(int &n){
	n=0;
	char c=getchar();
	while(c<'0' || c>'9') c=getchar();
	while(c>='0'&&c<='9') n=n*10+c-'0',c=getchar();
	return ;
}

int main(){
	in(T);
	int tid=0;
	while(T--){
		in(n);
		tid++;
		scanf("%s",c+1);
		scanf("%s",s+1);
		for(int i=1;i<=n;i++) g[i].clear(),vis[i]=0;
		bool okk=1;
		for(int i=1;i<n;i++){
			int u,v;
			in(u),in(v);
			okk&=(s[u]!=s[v]);
			g[u].emplace_back(v);
			g[v].emplace_back(u);
		}
		bool ok=1;
		for(int i=1;i<=n;i++) ok&=(c[i]==s[i]);
		if(ok){puts("TAK");continue;}
		if(n==1){puts("NIE");continue;}
		if(okk){puts("NIE");continue;}
		int ss1=0,ss2=0;
		for(int i=1;i<=n;i++) ss1|=(1<<(c[i]-'0')),ss2|=(1<<(s[i]-'0'));
		if(__builtin_popcount(ss1)<__builtin_popcount(ss2)){puts("NIE");continue;}
		if(max(__builtin_popcount(ss1),__builtin_popcount(ss2))==1&&ss1!=ss2){puts("NIE");continue;}
		int mx=0,mn=1e9,u=0;
		for(int i=1;i<=n;i++){
			mx=max(mx,(int)g[i].size());
			if(mn>g[i].size()) mn=g[i].size(),u=i;
		}
		if(mx<=2){
			int s1=1,s2=1,l1=c[u],l2=s[u];
			vis[u]=1;
			if(c[u]!=s[u]) s1--;
			for(int i=1;i<n;i++){
				int vv;
				for(int v:g[u]) if(!vis[v]) vv=v;
				vis[u]=1;
				if(l1!=c[vv]) s1++;
				if(l2!=s[vv]) s2++;
				l1=c[vv],l2=s[vv];
				u=vv;
			}
			if(c[u]!=s[u]) s1--;
			if(s1>=s2) puts("TAK");
			else puts("NIE");
		}
		else puts("TAK");
	}

	return 0;
}
```
