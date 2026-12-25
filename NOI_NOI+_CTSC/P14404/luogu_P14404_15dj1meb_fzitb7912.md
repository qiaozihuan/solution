## 分析

首先按照 $B_i,D_i$ 升序排序。

那么对于一个 $2$ 小时后的结果 $i$，它在结束时可以变成任意 $D_j \ge B_i$，代价为 $[A_i \ne C_j]$。相当于 $[pos_i,n]$ 这些都可以选，且当 $A_i =C_j$ 时不需要代价。

现在要给每个点匹配一个点，使得代价和最小，且不能匹配相同的点。

如果 $x \to X,y \to Y$：

1. $A_x =C_X \land A_y=C_Y$。代价为 $0$。
2. $A_x =C_X \land A_y \ne C_Y$，在能交换的情况下，交换没用。
3. $A_x \ne C_X \land A_y =C_Y$，同上。
4. $A_x \ne C_X \land A_y\ne C_Y$。
   1. $A_x =C_Y \lor A_y=C_{X}$，在能交换的情况下，交换更优。
   2. $A_x \ne C_Y \land A_y \ne C_X$，交换没用。

同时由于 $pos_i$ 单增，所以首先尽量给每个点匹配最右边和它颜色相同的点不劣。剩下的点一定要代价。

但是直接给每个点匹配最右边能匹配上的颜色相同的点，会有些点匹配不上的情况。就比如：

```
3
1 0
2 1
3 2

3 0
1 1
3 2
```

此时 $1$ 匹配 $2$，$3$ 匹配 $3$ 的话，$2$ 就配不上了。

发现可以倒着直接做，因为我们的决策是优先给能匹配上的点匹配不劣。所以倒着枚举 $i$，每次找到一个最小的 $j$，使得它们颜色相同且 $B_i \le D_j$ 且 $i$ 可以匹配上 $j$。类似于染色法，如果这个 $j$ 已经被匹配了，但是匹配它的点和它颜色不同，那么在这个点可匹配其它点的情况下我们也是可以让 $i,j$ 匹配的。如果不存在，找到最小的一个 $j$，使得 $B_i \le D_j$ 即可。直接做时间复杂度 $O(n^2)$。

考虑优化这个过程。首先找到第一个同色未匹配点可以直接拿 set 进行二分，时间复杂度 $O(\log n)$。找到第一个未匹配点也可以用 set。而对于找第一个同色被匹配且该匹配点和它颜色不同且可以撤销匹配的点，根据 $pos_i$ 随 $i$ 增加不降，如果存在，一定是第一个被匹配且匹配点和它颜色不同的同色点。这个也可以拿 set 维护。总时间复杂度 $O(n\log n)$。

## 代码

```cpp
const int N=1e6+10;
int n;
pii a[N],b[N];
int vis[N],fr[N];
set<pii> s1[N],s2,s3[N];

il void solve(){
	n=rd; int res=0;
	for(re int i=1;i<=n;++i) a[i]={rd,rd};
	for(re int i=1;i<=n;++i) b[i]={rd,rd};
	sort(a+1,a+n+1,[](pii x,pii y){
		return x.y<y.y;
	});
	sort(b+1,b+n+1,[](pii x,pii y){
		return x.y<y.y;
	});
	for(re int i=1;i<=n;++i){
		s1[b[i].x].insert({b[i].y,i});
		s2.insert({b[i].y,i});
	}
	for(re int i=n;i>=1;--i){
		int pos1=n+1,pos2=n+1;
		auto it=s1[a[i].x].lower_bound({a[i].y,0});
		if(it!=s1[a[i].x].end()){
			pii x=(*it);
			pos1=x.y;
		}
		it=s3[a[i].x].lower_bound({a[i].y,0});
		if(it!=s3[a[i].x].end()){
			pii x=(*it);
			pos2=x.y;
			int u=fr[pos2];
			if(s2.lower_bound({a[u].y,0})!=s2.end()) ;
			else pos2=n+1;
		}
		if(pos1!=n+1||pos2!=n+1){
			if(pos1<pos2){
				fr[pos1]=i;
				s2.erase({b[pos1].y,pos1});
				s1[a[i].x].erase({b[pos1].y,pos1});
			}
			else{
				int u=fr[pos2];
				it=s2.lower_bound({a[u].y,0});
				pii x=(*it);
				fr[x.y]=u;
				s2.erase({b[x.y].y,x.y});
				s1[b[x.y].x].erase({b[x.y].y,x.y});
				s3[b[x.y].x].insert({b[x.y].y,x.y});
				s3[a[i].x].erase({b[pos2].y,pos2});
			}
			continue;
		} ++res;
		it=s2.lower_bound({a[i].y,0});
		pii x=(*it);
		fr[x.y]=i;
		s2.erase(x);
		s1[b[x.y].x].erase({b[x.y].y,x.y});
		s3[b[x.y].x].insert({b[x.y].y,x.y});
	}
	cout<<res<<"\n";
    return ;
}
```
