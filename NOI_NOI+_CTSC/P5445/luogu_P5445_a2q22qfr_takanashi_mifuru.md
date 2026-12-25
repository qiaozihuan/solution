考虑维护一个 $(n+1)\times(n+1)$ 的布尔类型矩阵 $LTDZ$，其中 $LTDZ_{i,j}$ 表示如果保持当前状态不动直到 $m$ 次操作结束，$i$ 和 $j$ 有多少个时刻联通。

再维护两个长度为 $n$ 的数组 $L$ 和 $R$ 表示最左端到哪个点，最右端到哪个点。

这个 $L$ 数组和 $R$ 数组是很好更新的，假设 $x$ 到 $x+1$ 的路灯断开了，假设断开路灯之前 $x$ 能往左最远能走到 $lt$，$x+1$ 能往右最远走到 $rt$，中间的边断开了那么 $[x,lt]$ 里面的所有点往右都只能走到 $x$了，而 $[x+1,rt]$ 里面的所有点往左都只能走到 $x+1$ 了，这个操作反过来做就是把灯打开的操作，于是拿两棵区间赋值单点求值的线段树维护就好了。

然后我们考虑怎么维护 $LTDZ$，最开始的 $LTDZ$ 是好维护的，很明显所有可达的点都赋值为 $m$ 就可以了。

考虑修改怎么办，容易发现如果打开 $x$ 和 $x+1$ 之间的路灯，那么 $[lt,x]$ 到 $[x,rt]$ 的所有点都可达了，如果关闭则反之。

假设这是第 $i$ 次操作，那么我们就让所有新变得可达的点加上 $m-i$，表示如果他保持现在的状态一直到操作结束，就会多出 $m-i$ 个时刻这两个点可达。

如果是断掉的话我们就把他减掉 $m-i$，这个时候假设之前第 $j$ 次操作变得可达，这次变得不可达，中间的贡献差是 $(m-j)-(m-i)=m-i-m+j=j-i$，正好是两次操作之间的时间差。

于是维护 $LTDZ$ 就变成了维护矩形加单点查询，二维差分一下变成单点加矩形差分，可以直接树套树。

代码如下，我觉得还是比较可读的。

```cpp
#include<bits/stdc++.h>
using namespace std;
int read(){
	int s=0,w=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-'){
			w=-1;
		}
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		s=s*10+ch-'0';
		ch=getchar();
	}
	return s*w;
}
class SegTree{ 
	public:
	int cnt=0;
	int rt[300005<<2];
	int Tree[50000005];
	int lson[50000005];
	int rson[50000005];
	void pushup(int cur){
		Tree[cur]=Tree[lson[cur]]+Tree[rson[cur]];
		return;
	}
	void update(int &cur,int lt,int rt,int Q,int val){
		if(lt>Q||rt<Q){
			return;
		}
		if(!cur)cur=++cnt;
		if(lt==rt&&lt==Q){
			Tree[cur]+=val;
			return; 
		}
		int mid=lt+rt>>1;
		update(lson[cur],lt,mid,Q,val);
		update(rson[cur],mid+1,rt,Q,val);
		pushup(cur);
		return;
	}
	int query(int cur,int lt,int rt,int qx,int qy){
		if(lt>qy||rt<qx){
			return 0;
		}
		if(!cur){
			return 0;
		}
		if(lt>=qx&&rt<=qy){
			return Tree[cur];
		}
		int mid=lt+rt>>1;
		return query(lson[cur],lt,mid,qx,qy)+query(rson[cur],mid+1,rt,qx,qy);
	}
}P;
class SegSegTree{
	public:
	void update(int cur,int lt,int rt,int Qx,int Qy,int val){
		if(lt>Qx||rt<Qx)return;
		if(lt==rt&&lt==Qx){
			P.update(P.rt[cur],1,300001,Qy,val);
			return;
		}
		int mid=lt+rt>>1;
		update(cur<<1,lt,mid,Qx,Qy,val);
		update(cur<<1|1,mid+1,rt,Qx,Qy,val);
		P.update(P.rt[cur],1,300001,Qy,val);
		return;
	}
	int query(int cur,int lt,int rt,int Ql,int Qr,int Qx,int Qy){
		if(lt>Qr||rt<Ql){
			return 0;
		}
		if(lt>=Ql&&rt<=Qr){
			return P.query(P.rt[cur],1,300001,Qx,Qy);
		}
		int mid=lt+rt>>1;
		return query(cur<<1,lt,mid,Ql,Qr,Qx,Qy)+query(cur<<1|1,mid+1,rt,Ql,Qr,Qx,Qy);
	}
}Q;
int n,m;
bool vis[300005];
void Add(int lt,int rt,int qx,int qy,int val){
	Q.update(1,1,300001,lt,qx,val);
	Q.update(1,1,300001,rt+1,qx,-val);
	Q.update(1,1,300001,lt,qy+1,-val);
	Q.update(1,1,300001,rt+1,qy+1,val);
	return;
}
class Seg{
	public:
	int Tree[300005<<2];
	int Tag[300005<<2];
	void pushup(int cur){
		Tree[cur]=Tree[cur<<1]+Tree[cur<<1|1];
		return;
	}
	void addtag(int cur,int lt,int rt,int val){
		Tag[cur]=val;
		Tree[cur]=(rt-lt+1)*val;
		return;
	}
	void pushdown(int cur,int lt,int rt){
		if(!Tag[cur])return;
		int mid=lt+rt>>1;
		addtag(cur<<1,lt,mid,Tag[cur]);
		addtag(cur<<1|1,mid+1,rt,Tag[cur]);
		Tag[cur]=0;
		return;
	}
	void update(int cur,int lt,int rt,int qx,int qy,int val){
		if(lt>qy||rt<qx){
			return;
		}
		if(lt>=qx&&rt<=qy){
			addtag(cur,lt,rt,val);
			return;
		}
		pushdown(cur,lt,rt);
		int mid=lt+rt>>1;
		update(cur<<1,lt,mid,qx,qy,val);
		update(cur<<1|1,mid+1,rt,qx,qy,val);
		pushup(cur);
		return;
	}
	int query(int cur,int lt,int rt,int Q){
		if(lt>Q||rt<Q){
			return 0;
		}
		if(lt>=Q&&rt<=Q){
			return Tree[cur];
		}
		pushdown(cur,lt,rt);
		int mid=lt+rt>>1;
		return query(cur<<1,lt,mid,Q)+query(cur<<1|1,mid+1,rt,Q);
	}
}L,R;
signed main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		char c;
		cin>>c;
		vis[i]=c-'0';
	}
	int len=0;
	for(int i=n+1;i>=1;i--){
		if(vis[i]==0){
			Add(i,i,i,i,m);
			len=0;
			continue;
		}
		len++;
		Add(i,i,i,i+len,m);
	}
	len=0;
	for(int i=1;i<=n+1;i++){
		int j=i;
		while(vis[j])j++;
		L.update(1,1,300001,i,j,i);
		R.update(1,1,300001,i,j,j);
		i=j;
	}
	for(int i=1;i<=m;i++){
		string opt;
		cin>>opt;
		if(opt=="query"){
			int x,y;
			x=read(),y=read();
			if(x>y)swap(x,y);
			int tmp=Q.query(1,1,300001,1,x,1,y);
			if(R.query(1,1,300001,x)>=y){
				tmp-=(m-i);
			} 
			printf("%d\n",tmp);
		}
		else{
			int x;
			x=read();
			vis[x]^=1;
			int lt=L.query(1,1,300001,x); 
			int rt=R.query(1,1,300001,x+1);
			if(vis[x]){
				L.update(1,1,300001,x+1,rt,lt);
				R.update(1,1,300001,lt,x,rt);
				Add(lt,x,x+1,rt,m-i);
			}
			else{
				L.update(1,1,300001,x+1,rt,x+1);
				R.update(1,1,300001,lt,x,x);
				Add(lt,x,x+1,rt,i-m);
			}
		}
	}
	return 0;
}
```
