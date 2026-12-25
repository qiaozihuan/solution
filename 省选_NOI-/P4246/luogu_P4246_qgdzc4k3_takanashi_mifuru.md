### sol1

很厉害的题。

首先第一步是想到用线段树。

然后我们来考虑维护区间的什么信息。

因为我们要求的是可达性所以我们维护可达性，维护哪几个点呢？

是角落的四个点，非常明显，因为角落的四个点可以到达别的区间去。

这样的话区间也可以合并，然后我们询问问的时候要怎么做呢？

然后你说，诶这还不简单，我直接合并区间，然后对于一个区间问他们两个是否可达就可以了！

实际上他假掉了。

![](https://pic.imgdb.cn/item/64ddd238661c6c8e5456a594.jpg)

如上图，从第 $1$ 行第 $2$ 列走到第 $2$ 行第 $4$ 列，如果你只合并区间 $[2,4]$ 的话，结果就是走不过去。

怎么解决呢？

对于每次询问，把区间的起点往前的前缀和终点往后的后缀信息处理出来，然后处理出相邻点的可达性，然后就简单了，我们把三段的可达性拼起来就知道我们能不能直接走过去了！

非常聪明的解法！

代码：

```cpp
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n;
bool tag[100005][2];
class SegTree{
	public:
	struct node{
		int lt,rt;
		bool Tag[4][4];
	}Tree[100005<<2];
	int rnk[100005];
	node merge(node a,node b){
		node tmp;
		for(int i=0;i<4;i++){
			for(int j=0;j<4;j++){
				tmp.Tag[i][j]=false;
			}
		}
		tmp.lt=a.lt;
		tmp.rt=b.rt;
		tmp.Tag[0][1]=a.Tag[0][1];
		tmp.Tag[1][0]=a.Tag[1][0];
		tmp.Tag[2][3]=b.Tag[2][3];
		tmp.Tag[3][2]=b.Tag[3][2];
		for(int i=0;i<2;i++){
			for(int j=2;j<4;j++){
				for(int k=0;k<2;k++){
					if(a.Tag[i][k|2]&&b.Tag[j][k]&&tag[a.rt][k]){
						tmp.Tag[i][j]=true;
						tmp.Tag[j][i]=true;
					}
				}
			}
		}
		for(int k=2;k<4;k++){
			if(a.Tag[0][k]&&a.Tag[1][(k)^1]&&tag[a.rt][0]&&tag[a.rt][1]){
				if(b.Tag[0][1]){
					tmp.Tag[0][1]=tmp.Tag[1][0]=true;
				}
			}
		}
		for(int k=0;k<2;k++){
			if(b.Tag[2][k]&&b.Tag[3][(k)^1]&&tag[a.rt][0]&&tag[a.rt][1]){
				if(a.Tag[2][3]){
					tmp.Tag[2][3]=tmp.Tag[3][2]=true;
				}
			}
		}
		return tmp;
	}
	void pushup(int cur){
		Tree[cur]=merge(Tree[cur<<1],Tree[cur<<1|1]);
		return;
	}
	void build(int cur,int lt,int rt){
		if(lt==rt){
			Tree[cur].Tag[0][2]=Tree[cur].Tag[2][0]=true;
			Tree[cur].Tag[1][3]=Tree[cur].Tag[3][1]=true;
			Tree[cur].lt=lt;
			Tree[cur].rt=rt;
			return;
		}
		int mid=lt+rt>>1;
		build(cur<<1,lt,mid);
		build(cur<<1|1,mid+1,rt);
		rnk[mid]=cur;
		pushup(cur);
		return;
	}
	void updateH(int cur,int lt,int rt,int Q,int k){
		if(lt>Tree[Q].rt||rt<Tree[Q].lt){
			return;
		}
		if(cur==Q){
			pushup(cur);
			return;
		}
		int mid=lt+rt>>1;
		updateH(cur<<1,lt,mid,Q,k);
		updateH(cur<<1|1,mid+1,rt,Q,k);
		pushup(cur);
		return;
	}
	void updateS(int cur,int lt,int rt,int Q,bool val){
		if(lt>Q||rt<Q){
			return;
		}
		if(lt==rt&&lt==Q){
			for(int i=0;i<4;i++){
				for(int j=0;j<4;j++){
					if(i==j)continue;
					Tree[cur].Tag[i][j]=val; 
				}
			}
			Tree[cur].Tag[0][2]=Tree[cur].Tag[2][0]=true;
			Tree[cur].Tag[1][3]=Tree[cur].Tag[3][1]=true;
			return;
		}
		int mid=lt+rt>>1;
		updateS(cur<<1,lt,mid,Q,val);
		updateS(cur<<1|1,mid+1,rt,Q,val);
		pushup(cur);
		return;
	}
	node query(int cur,int lt,int rt,int qx,int qy){
		if(lt>=qx&&rt<=qy){
			return Tree[cur];
		}
		int mid=lt+rt>>1;
		if(mid<qx){
			return query(cur<<1|1,mid+1,rt,qx,qy);
		}
		if(mid+1>qy){
			return query(cur<<1,lt,mid,qx,qy);
		}
		return merge(query(cur<<1,lt,mid,qx,qy),query(cur<<1|1,mid+1,rt,qx,qy));
	}
	void solve(){
		int stx,sty,edx,edy;
		scanf("%lld%lld%lld%lld",&stx,&sty,&edx,&edy);//
		stx--,edx--;
		if(sty>edy){
			swap(stx,edx);
			swap(sty,edy);
		}
		node Pre=query(1,1,n,1,sty);
		node Mid=query(1,1,n,sty,edy);
		node Suf=query(1,1,n,edy,n);
		bool tag1=Pre.Tag[2][3];
		bool tag2=Suf.Tag[0][1];
		bool ans=false;
		for(int i=0;i<2;i++){
			for(int j=2;j<4;j++){
				if(Mid.Tag[i][j]){
					if((tag1||stx==i)&&(tag2||edx+2==j)){
						ans=true;
					}
				}
			}
		}
		if(ans){
			puts("Y");
		}
		else{
			puts("N");
		}
	}
}P;
signed main(){
	scanf("%lld",&n);
	for(int i=1;i<n;i++){
		tag[i][0]=tag[i][1]=false;
	}
	P.build(1,1,n);
	string S;
	while(cin>>S){
		if(S=="Exit"){
			break;
		}
		if(S=="Open"){
			int stx,sty,edx,edy;
			scanf("%lld%lld%lld%lld",&stx,&sty,&edx,&edy);
			if(sty>edy){
				swap(stx,edx);
				swap(sty,edy);
			}
			if(stx^edx){
				P.updateS(1,1,n,sty,true);
			}
			else{
				tag[sty][stx-1]=true;
				P.updateH(1,1,n,P.rnk[sty],stx-1);
			}
		}
		else{
			if(S=="Close"){
				int stx,sty,edx,edy;
				scanf("%lld%lld%lld%lld",&stx,&sty,&edx,&edy);
				if(sty>edy){
					swap(stx,edx);
					swap(sty,edy);
				}
				if(stx^edx){
					P.updateS(1,1,n,sty,false);
				}
				else{
					tag[sty][stx-1]=false;
					P.updateH(1,1,n,P.rnk[sty],stx-1);
				}
			}
			else{
				P.solve();
			}
		}
	}
	return 0;
}
```


### sol2

实际上加边删边判连通性的问题你可以对于每条边把他存在与否丢到时间轴上，然后线段树分治套可撤销并查集判连通性可以直接过。
