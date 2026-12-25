发现一个事实：当一张牌被放下后，其之后的所有点数小于这张牌的牌都会放下。

这启示我们在每一半中，若一张牌没有被前面的牌捆绑，则令其与后面第一个比其大的数之前的所有数捆绑。

我们设一组的代表元为发起捆绑的那张牌的点数。容易发现，代表元为这一组的第一个元素，并且一定是这组的最大值。

在如此分组后，我们可以发现每一堆中每组代表元不降。并且在每一次洗牌过后，所有组代表元组成的序列不降。

以样例3为例：

初始为 ``7 5 2 9 10 8 4 3 6 1``。

在进行如上分组后为 ``7 5 2`` `9` `10` `8 4 3 6 1`。

在排序后为 `7 5 2` `8 4 3 6 1` `9` `10`。

注意到在洗牌后，可能会有一组跨过 $\frac{n}{2}$ 与 $\frac{n}{2}+1$，因此我们需要对这组进行分割。

具体地，我们暴力从 $\frac{n}{2}$ 与 $\frac{n}{2}+1$ 分割这组，如 ``7 5 2`` ``8 4`` ``3 6 1`` ``9 10``。

然后我们可以发现 $\frac{n}{2}+1$ 所在的这一组可能不满足“第一个元素为最大值”的性质。

此时我们需要再次分割。

具体地，我们找出以 $\frac{n}{2}+1$ 为开头的合法组，然后从合法组与其余部分分割，再处理其余部分。

如对 `3 6 1` 进行分割的过程中，我们发现以 $3$ 为开头的合法组只有 $3$ 本身，于是将 `3 6 1` 分割为 `3` `6 1`。然后发现以 $6$ 为开头的合法组正好为 `6 1`，不用分割，此时结束分割过程。

我们考虑用权值线段树来维护排序、分割以及查询的过程。具体地，令 $len_i$ 为以值 $i$ 为开头的组的长度（若 $i$ 不是任何组的开头，则令 $len_i$ 为 $0$ ），并用权值线段树维护区间和。

当进行查询时，在权值线段树上二分出所在组的代表元素，并用区间求和求出代表元素之前有多少个元素。因为同一个组内的相对位置关系与初始序列相同，所以在定位代表元素的位置后直接用初始元素的相对位置信息求出答案。时间复杂度 $O(\log n)$。

在进行分割时，首先将跨过中点的组分割开，然后对后面的组进行检查并分割。设 $j$ 为大于 $a_i$ 的第一个元素的位置，则若一个组以 $a_i$ 为代表元，那个组的长度一定不超过 $j-i$。所以我们在分割以 $a_i$ 为开头的组时直接从第 $i-j$ 个数分开即可。这也可以用权值线段树维护。时间复杂度 $O(\log n)$。

又观察到最多有 $n$ 个段，故最多进行 $n$ 次分割操作。

时间复杂度 $O((n+q)\log n)$。

```
#include<bits/stdc++.h>

using namespace std;

const int maxn=1e6;
int n,q;
bool ed;

int sum[(maxn<<2)+5];
int rev[maxn+5];
int a[maxn+5];
int cnt[maxn+5];

void pushup(int now){
	sum[now]=sum[now<<1]+sum[now<<1|1];
}

void update(int now,int from,int to,int pos,int value){
	if(from==to){
		sum[now]=value;
		return;
	}
	int mid=(from+to)>>1;
	if(pos<=mid){
		update(now<<1,from,mid,pos,value);
	}
	else{
		update(now<<1|1,mid+1,to,pos,value);
	}
	pushup(now);
}

int getsum(int now,int from,int to,int ql,int qr){
	if(from==ql&&to==qr){
		return sum[now];
	}
	int ans=0;
	int mid=(from+to)>>1;
	if(ql<=mid){
		ans+=getsum(now<<1,from,mid,ql,min(qr,mid));
	}
	if(mid<qr){
		ans+=getsum(now<<1|1,mid+1,to,max(mid+1,ql),qr);
	}
	return ans;
}

int find(int now,int from,int to,int k){
	if(from==to){
		return from;
	}
	int mid=(from+to)>>1;
	if(k<=sum[now<<1]){
		return find(now<<1,from,mid,k);
	}
	else{
		return find(now<<1|1,mid+1,to,k-sum[now<<1]);
	}
}

int split(int value,int pre){
	int det=getsum(1,1,n,value,value)-pre;
	int now=a[rev[value]+pre];
	update(1,1,n,value,pre);
	update(1,1,n,now,det);
	return now;
}

void sort(){
	if(ed){
		return;
	}
	int p=find(1,1,n,n/2);
	int q=find(1,1,n,n/2+1);
	if(p!=q){
		ed=1;
		return;
	}
	int presum=getsum(1,1,n,1,p-1);
	int now=split(p,n/2-presum);
	while(1){
		int len=getsum(1,1,n,now,now);
		if(len>cnt[rev[now]]){
			now=split(now,cnt[rev[now]]);
		}
		else{
			break;
		}
	}
}

int ask(int x){
	int in=find(1,1,n,x);
	int presum;
	if(in==1){
		presum=0;
	}
	else
		presum=getsum(1,1,n,1,in-1);
	return a[rev[in]+x-presum-1];
}

vector<pair<int,int>> quary[maxn+5];
int answer[maxn+5];

int main(){
	cin>>n>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		rev[a[i]]=i;
	}
	stack<int> work;
	for(int i=1;i<=n;i++){
		cnt[i]=1;
	}
	for(int i=n;i>=1;i--){
		while(!work.empty()&&a[i]>a[work.top()]){
			cnt[i]+=cnt[work.top()];
			work.pop();
		}
		work.push(i);
	}
	for(int i=1;i<=n/2;i++){
		int j;
		for(j=i+1;j<=n/2&&a[j]<a[i];j++);
		update(1,1,n,a[i],j-i);
		i=j-1;
	}
	for(int i=n/2+1;i<=n;i++){
		int j;
		for(j=i+1;j<=n&&a[j]<a[i];j++);
		update(1,1,n,a[i],j-i);
		i=j-1;
	}
	for(int i=1;i<=q;i++){
		int t,x;
		cin>>t>>x;
		t=min(t,n);
		quary[t].push_back(make_pair(x,i));
	}
	for(auto i:quary[0]){
		answer[i.second]=a[i.first];
	}
	for(int i=1;i<=n;i++){
		for(auto j:quary[i]){
			answer[j.second]=ask(j.first);
		}
		sort();
	}
	for(int i=1;i<=q;i++){
		cout<<answer[i]<<'\n';
	}
}
