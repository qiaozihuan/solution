## 1. Description

有 $n$ 个带标号的珠子，第 $i$ 个珠子的价值为 $a_i$，现在可以取出一个珠子的子集组成项链，将所有项链以权值为第一关键字，构成项链的珠子编号的字典序为第二关键字排序，求排名为 $k$ 的项链的价值与所用的珠子集合。

注意：空集也算一条项链。

## 2. Solution

这道题要是尝试将两问一起写的话是很难做的 ~~（你怎么知道我打模拟赛时拼尽全力只拿下 70 分？）~~。

所以我们考虑将两问分开写，首先求出排名为 $k$ 的项链的价值，这时的做法类似于使用可持久化左偏树的 $k$ 短路，我们首先将 $k$ 值减一，去掉空集的情况，然后将整个序列排序，使用一个堆维护当前拓展出的所有状态 $(sum,pre)$ 表示已经取得权值为 $sum$，而前一个取的珠子编号为 $pre$，那么在开始的时候向堆中放入一个二元组 $(a_1,1)$，然后每一次取出当前最小的状态 $(sum,pre)$，将其拓展为两个 $(sum+a_{pre+1},pre+1)$ 和 $(sum-a_{pre}+a_{pre+1},pre+1)$，重复 $k$ 次之后就可以得到排名为 $k$ 的项链的权值大小。

考虑证明这样做的正确性，首先证明每一次取出的都是当前未被考虑的所有状态中权值最小的那一个。

这个结论其实是显然的，类似于证明 Dijkstra 的正确性，因为我们已经将 $a$ 排序且所有权值均为正整数，所以根据我们的拓展方式， 由一个状态只能拓展出权值不小于当前状态的新状态，而我们取出了当前所有已经拓展出的状态中权值最小的一个状态，所以后面的状态不管如何拓展，都不可能拓展出一个权值比这个状态更小的新状态了，因此这一部分的正确性得以保证。

还需要证明，这样拓展会不重不漏，这很容易想到，因为对于两条不同的拓展路径，我们总是可以找到这两条不同的拓展路径最后一个相同的状态，因为两条拓展路径不同，而这是最后一个相同状态，因此两条拓展路径一个选择了 $(sum+a_{pre+1},pre+1)$ 一个选择了 $(sum-a_{pre}+a_{pre+1},pre+1)$，那么第一条路径的结果一定包含 $a_{pre}$，而第二条路径的结果一定不含 $a_{pre+1}$，那么这两条路径拓展出的结果就一定不会相同，也就不会重复。而显然，一个状态一定可以由这样的拓展方式得到，因为每一次决策相当于决策第 $pre$ 个珠子是否选择，因而一定可以得到任意的状态，那么就不会遗漏。

然后我们需要求出对应的方案，这里假设已经求出了和答案 $ans$ 权值相同且排名小于等于 $k$ 的方案数 $cnt$，这个可以在求解第一问时顺带求出，这里不过多赘述。

那么可以直接暴力搜索，设定两个参数：$now$ 和 $pre$，分别表示当前取出方案的权值和为 $now$，上一个取数 $pre$，那我们从 $pre+1$ 到 $n$ 依次枚举所有不超过 $ans-now$ 的所有值，尝试取并向后递归，当 $now=ans$ 时表示找到了一种权值与 $ans$ 相同的方案，那么我们把 $cnt$ 减一，如果此时 $cnt$ 等于 $0$，那么就说明已经找到排名为 $k$ 的方案，输出即可。

这么做的正确性显然，因为我们是从前到后枚举所有满足条件的值，所以先找到的方案字典序一定更小，由于权值相同，排名也就更小。

但是暴力枚举显然会 T，需要上个数据结构来维护，使用线段树或倍增 st 表均可。

这样做显然只会递归 $K$ 次，因为每一次递归相当于得到一条项链，这条项链的排名一定小于等于 $K$，那么也就只会递归 $K$ 次。

时间复杂度为 $O((k+n)\log n+k\log k)$。

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
#define ll long long
#define Node pair<ll,int>
const int N=1e6+5;
int n,k,cnt;
ll ans;
int a[N],b[N],st[25][N];
bool vis[N];
priority_queue<Node,vector<Node>,greater<Node>>q;
int query(int l,int r){
	int j=__lg(r-l+1);
	return min(st[j][l],st[j][r-(1<<j)+1]);
}
int find(int L,int x){
	if(query(L,n)>x)return n+1;
	for(int i=min(20,__lg(n-L)+1);i>=0;i--){
		if(L+(1<<i)-1>n)continue;
		if(st[i][L]>x)
			L+=(1<<i);
	}
	return L;
}
void dfs(int now,int pre){
	if(now==0){
		 cnt--;
		 if(!cnt){
		 	for(int i=1;i<=n;i++)
		 		if(vis[i])write(i),Spa;
		 	Nxt,exit(0);
		 }
		 return ;
	}
	for(int i=pre+1,res;i<=n;i=res+1){
		res=find(i,now);
		if(res>n)return ;
		vis[res]=1;
		dfs(now-a[res],res);
		vis[res]=0;
	}
}
signed main(){
	read(n),read(k);
	for(int i=1;i<=n;i++)read(a[i]);
	if(k==1){
		puts("0");
		exit(0);
	}
	memcpy(b+1,a+1,sizeof(int)*n);
	sort(b+1,b+n+1);
	k--;
	q.push({b[1],1});
	ans=-1;
	while(k--){
		Node tmp=q.top();
		q.pop();
		if(tmp.first==ans)cnt++;
		else ans=tmp.first,cnt=1;
		if(tmp.second==n)continue;
		q.push({tmp.first+b[tmp.second+1],tmp.second+1});
		q.push({tmp.first-b[tmp.second]+b[tmp.second+1],tmp.second+1});
	}
	write(ans),Nxt;
	for(int i=1;i<=n;i++)st[0][i]=a[i];
	for(int i=1;i<=20;i++)
		for(int j=1;j+(1<<i)-1<=n;j++)
			st[i][j]=min(st[i-1][j],st[i-1][j+(1<<i-1)]);
	dfs(ans,0);
}
```
