> 忘记的名字还可以重新记住
>
> 但是失去的记忆却无可挽回
>
> 这个将要崩坏的自己，还能被称作珂朵莉吗？
>
> 可即便这样的感情，我也想要毫无保留地去珍惜
>
> 因为如果连这种感情都失去的时候
>
> 我大概就会……彻底消失吧

## 题解

首先，将询问离线，这样会舒服很多。然后我们考虑扫描线。

我们把询问按 $r$ 排序。然后我们需要查询每个 $r$ 的答案。

我们从 $1$ 开始不断向右移动 $r$。

每次加入一个 $r$ 时，会有一部分 $l$ 受影响。我们暴力的去找每一个 $l$。可能会受到的影响有：

- 可能存在一段从 $a_l$ 到 $a_r-1$ 的值域连续段 $(a_l<a_r)$，当加入 $r$ 时，值域连续段长度 $+1$。

- 可能存在一段从 $a_r+1$ 到 $a_l$ 的值域连续段 $(a_l>a_r)$，当加入 $r$ 时，值域连续段长度 $+1$。

- 可能存在两段从 $a_{l1}$ 到 $a_r-1$ 的值域连续段和从 $a_r+1$ 到 $a_{l2}$ 的值域连续段 $(a_{l1}<a_r<a_{l2})$，当加入 $r$ 时，值域连续段长度等于两段长度和 $+1$。

然后我们发现一个显然的结论：由于只需要求长度 $\le10$ 的极长值域连续段，所以当一个 $l$ 受到影响时，当且仅当 $|a_l-a_r|\le10$，所以我们只需要把值在 $[a_r-11,a_r+11]$ 的位置揪出来然后更新就行了。用个数组（代码里面是 $lst$）维护即可。

（为什么要到 $11$ 呢？因为如果没到 $11$，而实际上到达 $11$ 时，代码还是以为只有 $10$，然后就去更新 $10$，这样很明显会 WA。所以实际用处是为了告诉代码已经超过 $10$ 了）

然后我们发现，当一个 $l$ 被更新时，影响的范围是一个区间，所以我们需要用到一个支持区间修改和单点查询的数据结构。在这里我们用的是树状数组。

## 代码

个人码风喜欢压行，请见谅。

```cpp
#include<bits/stdc++.h>
#define mp make_pair
#define pii pair<int,int>
#define st first
#define ed second
#define pb push_back
using namespace std;
const int N=1e6+10;
int n,m,a[N],lst[N],vis[N],t[20][N],ans[N][20];
vector<pii>q[N];
inline int lowbit(int x){return x&-x;}
void add(int x,int y,int z){while(y<=n)t[x][y]+=z,y+=lowbit(y);}
int query(int x,int y){int ret=0;while(y)ret+=t[x][y],y-=lowbit(y);return ret;}
int main(){
	cin>>n>>m;
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
	for(int i=1,l,r;i<=m;i++){
		scanf("%d%d",&l,&r);
		q[r].pb(mp(l,i));//离线询问 
	}
	for(int i=1;i<=n;i++){
		vector<int>v;
		v.pb(lst[a[i]]),v.pb(i);
		for(int j=max(1,a[i]-11);j<=a[i]+11;j++)if(lst[j]>lst[a[i]])v.pb(lst[j]);//注意这里要枚举到 11 个，因为要告诉代码已经超过 10 了。 
		sort(v.begin(),v.end());
		int l=0,r=0;
		for(int j=v.size()-1;j;j--){//从大到小更新
			int x=v[j],y=v[j-1];
			vis[a[x]]=1;
			while(vis[a[i]-l-1])l++;
			while(vis[a[i]+r+1])r++;
			int len=l+r+1;
			if(1<=l&&l<=10)add(l,y+1,-1),add(l,x+1,1);//删除旧的
			if(1<=r&&r<=10)add(r,y+1,-1),add(r,x+1,1);//同上 
			if(1<=len&&len<=10)add(len,y+1,1),add(len,x+1,-1);//加入新的 
		}
		for(int j:v)vis[a[j]]=0;
		for(pii j:q[i])for(int k=1;k<=10;k++)ans[j.ed][k]=query(k,j.st);//统计答案 
		lst[a[i]]=i;
	}
	for(int i=1;i<=m;i++){
		for(int j=1;j<=10;j++)printf("%d",ans[i][j]%10);
		printf("\n");
	}
	return 0; 
}
```

## 后话

第一次写黑题的题解，写的可能不是很好。

还有强烈推荐去看《末日时在做什么？有没有空？可以来拯救吗？》。~~不去研究珂学怎么能做得出来这道题呢？~~
