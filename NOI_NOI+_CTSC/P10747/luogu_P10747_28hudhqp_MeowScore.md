显而易见的一点，贿赂的人家数量不能少于盗窃的人家数量，而一定存在一组最优解，贿赂的人家数量和盗窃的人家数量相等。

比较好发现这个问题是具有单调性的，可以二分答案，如果要证明一下，假设在一组合法方案中，存在一户贿赂人家 $i$ 和一户盗窃人家 $j$，$m_j \leq p_i$，那么将这两户人家的操作撤销，方案仍然成立，而答案减小了 $1$；相反的，如果这样两户人家不存在，那么方案中所有盗窃人家的 $m$ 的最小值要大于所有贿赂人家的 $p$ 的最大值，随便在贿赂人家和盗窃人家各撤销一户，方案仍然合法。

二分答案之后问题转化为判定是否存在一组方案使得能够盗窃 $k$ 户人家。

假定对于两户人家 $i$ 和 $j$，我们贿赂其中一家并且盗窃另外一家，那么操作完之后剩余的金钱更多一定是更优的。如果盗窃 $i$ 人家并且贿赂 $j$ 人家更优，那么应当满足：$m_i-p_j>m_j-p_i$ 即 $m_i+p_i>m_j+p_j$。这也是本题的核心性质，我们把所有人家按照 $m_i+p_i$ 为关键字从大到小排序，一定存在一个分界点，使得偷窃的人家全部在它的左侧，贿赂的人家全部在它的右侧。那么对于每一次判定，我们直接枚举这一个分界点，然后在左侧选择最大的 $k$ 个 $m_i$，右侧选择最小的 $k$ 个 $p_i$。如果盗窃的金钱总和不少于贿赂消耗的金钱总和，则成立。

这一过程容易用优先队列维护，但是题解区画风过于正常，所以我使用权值线段树。值域较大需要动态开点。最终喜提原先最劣解两三倍的运行时间。

附一下代码。
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1000010;
const int lim=1000000010;//值域上界 
struct seg{
	int ls;
	int rs;
	int sum;//该值域区间所有元素之和 
	int tot;//该值域区间元素个数 
}st1[N*4],st2[N*4];
int id1,id2;
struct dat{
	int m;
	int p;
}a[N];
int cmp(dat x,dat y){
	return x.m+x.p>y.m+y.p;
}
void change1(int &p,int l,int r,int x){
	if(!p){
		id1++;
		p=id1;
	}
	if(l==r){
		st1[p].sum+=x;
		st1[p].tot++;
		return;
	}
	int mid=(l+r)/2;
	if(mid>=x)
		change1(st1[p].ls,l,mid,x);
	else
		change1(st1[p].rs,mid+1,r,x);
	st1[p].sum=st1[st1[p].ls].sum+st1[st1[p].rs].sum;
	st1[p].tot=st1[st1[p].ls].tot+st1[st1[p].rs].tot;
}
void change2(int &p,int l,int r,int x){
	if(!p){
		id2++;
		p=id2;
	}
	if(l==r){
		st2[p].sum+=x;
		st2[p].tot++;
		return;
	}
	int mid=(l+r)/2;
	if(mid>=x)
		change2(st2[p].ls,l,mid,x);
	else
		change2(st2[p].rs,mid+1,r,x);
	st2[p].sum=st2[st2[p].ls].sum+st2[st2[p].rs].sum;
	st2[p].tot=st2[st2[p].ls].tot+st2[st2[p].rs].tot;
}
int ans1,ans2;
void ask1(int root,int l,int r,int k){
	if(l==r){
		ans1+=k*l;
		return;
	} 
	if(st1[root].tot==k){
		ans1+=st1[root].sum;
		return;
	}
	int mid=(l+r)/2;
	if(st1[st1[root].rs].tot>=k){
		ask1(st1[root].rs,mid+1,r,k);
		return;
	}
	ans1+=st1[st1[root].rs].sum;
	ask1(st1[root].ls,l,mid,k-st1[st1[root].rs].tot);
}
void ask2(int root,int l,int r,int k){
	if(l==r){
		ans2+=k*l;
		return;
	}
	if(st2[root].tot==k){
		ans2+=st2[root].sum;
		return;
	}
	int mid=(l+r)/2;
	if(st2[st2[root].ls].tot>=k){
		ask2(st2[root].ls,l,mid,k);
		return;
	}
	ans2+=st2[st2[root].ls].sum;
	ask2(st2[root].rs,mid+1,r,k-st2[st2[root].ls].tot);
}
int n;
int pre[N],suf[N]; 
int check(int k){
	id1=0;
	id2=0;
	int rt1=0;
	int rt2=0;
	memset(st1,0,sizeof(st1));//st1存放m[i] 
	memset(st2,0,sizeof(st2));//st2存放p[i] 
	for(int i=1;i<=n;i++){
		change1(rt1,1,lim,a[i].m);
		if(i>=k){
			ans1=0;
			ask1(rt1,1,lim,k);
			pre[i]=ans1;//pre[i]表示前i个数最大的k个m[i]之和 
		}
	}
	for(int i=n;i>=1;i--){
		change2(rt2,1,lim,a[i].p);
		if(i<=n-k+1){
			ans2=0;
			ask2(rt2,1,lim,k);
			suf[i]=ans2;//suf[i]表示后i个数最小的k个p[i]之和 
		}
	}
	for(int i=k;i<=n-k;i++)
		if(pre[i]>=suf[i+1])
			return 1;
	return 0;
}
signed main(){
	cin>>n;
	for(int i=1;i<=n;i++)
		cin>>a[i].m;
	for(int i=1;i<=n;i++)
		cin>>a[i].p;
	sort(a+1,a+n+1,cmp);//按照m+p排序 
	int L=0,R=n/2;
	while(L<R){
		int mid=(L+R)/2+1;
		if(check(mid))
			L=mid;
		else
			R=mid-1;
	}
	cout<<L;
	return 0;
}
```
