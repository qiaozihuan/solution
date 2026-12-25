# 思路
将区间按照 $l$ 升序排序。

对于每个 $i$，考虑左边和右边分别算贡献。
## 左侧处理方法
左边是简单的。可以转化成 $\min(r_j,r_i)-l_i \ge k_i$。题目保证了 $k_i \le r_i-l_i$，所以只需满足 $r_j-l_i \ge k_i$ 即可。

将式子转化成 $r_j \ge l_i+k_i$，有人说这是平衡树的板子，但实际上存在离散化+树状数组做法可以将常数做到更小。具体见代码。
## 右侧处理方法
对于右边的贡献，依然转化式子。易得 $\min(r_j,r_i)-l_j \ge k_i$。拆成 $r_j-l_j \ge k_i$ 且 $r_i-l_j \ge k_i$。后者转化成 $l_j \le r_i-k_i$。

将 $l$ 数组离散化。令 $f_x$ 为最大的 $j$ 使得 $l_j \le x$，则答案为 $\sum_{j=i}^{f_{r_i-k_i}} [r_j-l_j \ge k_i]$。
### 处理方法 $1$
可以分块处理，每 $\sqrt N$ 个数一块，倒序处理时每处理完一个块就将块内数排序一下，整块的二分去处理，散块的暴力枚举处理。

别看 $O(N \sqrt N \log N)$ 的时间复杂度理论过不去，但实际上根本跑不满，常数也小，还是可以在一秒内通过本题的。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,ans[200010],ANS[200010],len,r[455][455],l[200010],g[200010],tr[200010],b[200010];
struct p{int a,b,c,id;bool operator<(const p&t){return a<t.a;}}s[200010];
long long sum;
void add(int a){for(int w=a;w<=n;w+=(w&-w))tr[w]++;}
int query(int i){int ans=0;while(i)ans+=tr[i],i-=(i&-i);return ans;}
int main(){
	scanf("%d",&n);len=sqrt(n);
	for(int w=1;w<=n;w++)scanf("%d%d%d",&s[w].a,&s[w].b,&s[w].c),s[w].b--,s[w].id=w,b[w]=s[w].b;
	sort(s+1,s+n+1),sort(b+1,b+n+1);
	for(int w=1;w<=n;w++)g[w]=(w-1)/len+1,l[w]=s[w].a,ans[w]+=query(n)-query(lower_bound(b+1,b+n+1,s[w].a+s[w].c-1)-b-1),add(lower_bound(b+1,b+n+1,s[w].b)-b);
	for(int w=n;w;w--){
		int p=upper_bound(l+1,l+n+1,s[w].b-s[w].c+1)-l-1;
		if(p<=w){
			r[g[w]][w-(g[w]-1)*len]=s[w].b-s[w].a+1;
			if((w-1)%len==0)sort(r[g[w]]+1,r[g[w]]+len+1);
			continue;
		}
		if(g[w]==g[p])for(int x=w+1;x<=p;x++)ans[w]+=(s[x].b-s[x].a+1)>=s[w].c;
		else{
			for(int x=w+1;g[x]==g[w];x++)ans[w]+=(s[x].b-s[x].a+1)>=s[w].c;
			for(int x=g[w]+1;x<g[p];x++)ans[w]+=(len-(lower_bound(r[x]+1,r[x]+len+1,s[w].c)-r[x])+1);
			for(int x=(g[p]-1)*len+1;x<=p;x++)ans[w]+=(s[x].b-s[x].a+1)>=s[w].c;
		}
		r[g[w]][w-(g[w]-1)*len]=s[w].b-s[w].a+1;
		if((w-1)%len==0)sort(r[g[w]]+1,r[g[w]]+len+1);
	}
	for(int w=1;w<=n;w++)ANS[s[w].id]=ans[w];
	for(int w=1;w<=n;w++)printf("%d\n",ANS[w]);
	return 0;
}
```
### 处理方法 $2$
实际上，存在 $O(N \sqrt N)$ 的处理方法。预处理每块的数据后按照 $k_i$ 从小到大处理，求整块答案时枚举块中第一个满足条件的数，显然这个值随着 $k_i$ 的增长单调不降，整块处理总时间 $O(\sqrt N \times \sqrt N)$，瓶颈在散块的 $O(N \sqrt N)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,ans[200010],ANS[200010],len,r[455][455],l[200010],g[200010],tr[200010],b[200010],k[455];
vector<pair<int,int>>Q[455];
struct p{int a,b,c,id;bool operator<(const p&t){return a<t.a;}}s[200010];
struct p2{int a,i;bool operator<(const p2&t){return a<t.a;}}s2[200010]; 
long long sum;
void add(int a){for(int w=a;w<=n;w+=(w&-w))tr[w]++;}
int query(int i){int ans=0;while(i)ans+=tr[i],i-=(i&-i);return ans;}
int main(){
	scanf("%d",&n);len=sqrt(n);
	for(int w=1;w<=n;w++)scanf("%d%d%d",&s[w].a,&s[w].b,&s[w].c),s[w].b--,s[w].id=w,b[w]=s[w].b;
	sort(s+1,s+n+1),sort(b+1,b+n+1);
	for(int w=1;w<=n;w++)s2[w]={s[w].c,w};
	sort(s2+1,s2+n+1);
	for(int w=1;w<=n;w++)g[w]=(w-1)/len+1,l[w]=s[w].a,ans[w]+=query(n)-query(lower_bound(b+1,b+n+1,s[w].a+s[w].c-1)-b-1),add(lower_bound(b+1,b+n+1,s[w].b)-b),r[g[w]][w-(g[w]-1)*len]=s[w].b-s[w].a+1;
	for(int w=1;w<=g[n];w++)sort(r[w]+1,r[w]+len+1),k[w]=1;
	for(int www=1;www<=n;www++){
		int w=s2[www].i;
		int p=upper_bound(l+1,l+n+1,s[w].b-s[w].c+1)-l-1;
		if(p<=w)continue;
		if(g[w]==g[p])for(int x=w+1;x<=p;x++)ans[w]+=(s[x].b-s[x].a+1)>=s[w].c;
		else{
			for(int x=w+1;g[x]==g[w];x++)ans[w]+=(s[x].b-s[x].a+1)>=s[w].c;
			for(int x=g[w]+1;x<g[p];x++){
				while(k[x]<=len&&s[w].c>r[x][k[x]])k[x]++;
				ans[w]+=len-k[x]+1;
			}
			for(int x=(g[p]-1)*len+1;x<=p;x++)ans[w]+=(s[x].b-s[x].a+1)>=s[w].c;
		}
	}
	for(int w=1;w<=n;w++)ANS[s[w].id]=ans[w];
	for(int w=1;w<=n;w++)printf("%d\n",ANS[w]);
	return 0;
}
```
