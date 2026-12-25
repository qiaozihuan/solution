# Solution

$\rm CDQ$ 分治模板题。

直接考虑 $m=4$ 的情况，并且分别求解 $\min$ 和 $\max$。

求 $\rm max$ 的操作可以通过取相反数化归为 $\rm min$。

对于每个 $k$，我们求出他对哪些 $(i,j)$ 是满足 $a_{k,i} + a_{k,j}$ 作为最小值。（很显然同一个 $(i,j)$ 可能有多个 $k$ 使值相同。所以可能要修改为严格偏序关系）

以 $k=1$ 为例，显然等价于：$a_{1,i}+a_{1,j} \le a_{2,i} + a_{2,j}$，$a_{1,i}+a_{1,j} \le a_{3,i} + a_{3,j}$，$a_{1,i}+a_{1,j} \le a_{4,i} + a_{4,j}$。

这时候考虑枚举 $i$，看看有多少个满足条件的 $j$，在答案里加入 $a_{k,i} \times 2cnt_j$。则必须分离 $i$ 和 $j$。

令 $c_{1,i} = a_{1,i} - a_{2,i}$，$c_{2,i} = a_{1,i} - a_{3,i}$，$c_{3,i}=a_{1,i}-a_{4,i}$。等价于：

$c_{1,i}+c_{1,j} \le 0$，$c_{2,i}+c_{2,j} \le 0$，$c_{3,i}+c_{3,j} \le 0$。这就是一个赤裸裸的三维偏序模版。（你也可以看出来，如果 $m < 4$，可以令 $c_{3,i} \equiv 0$。）

没被卡常。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=4e5+10;
int m,n,ans,tot,lcnt,a[5][MAXN],c[5][MAXN],tr[MAXN],lsh[MAXN];
void update(int pos,int v) {while(pos<=lcnt)tr[pos]+=v,pos+=pos&-pos;return ;}
int query(int pos) {int ans=0;while(pos)ans+=tr[pos],pos-=pos&-pos;return ans;}
struct INFO {int x,y,z,id,op;}t[MAXN],tmp[MAXN];
int cdq(int l,int r,int op) {
	if(l==r) return 0;
	int mid=(l+r>>1),ans=cdq(l,mid,op)+cdq(mid+1,r,op);
	vector<int> upd;
	int L=l,R=mid+1,pos=0;
	while(L<=mid&&R<=r) {
		if(t[L].y<=t[R].y) {
			tmp[++pos]=t[L];
			if(t[L].op==0) update(t[L].z,1),upd.push_back(t[L].z);
			L++;
		}
		else {
			tmp[++pos]=t[R];
			if(t[R].op==1) ans+=a[op][t[R].id]*query(t[R].z);
			R++;	
		}
	}
	while(L<=mid) {
		tmp[++pos]=t[L];
		if(t[L].op==0) update(t[L].z,1),upd.push_back(t[L].z);
		L++;
	}
	while(R<=r) {
		tmp[++pos]=t[R];
		if(t[R].op==1) ans+=a[op][t[R].id]*query(t[R].z);
		R++;
	}
	ffor(i,l,r) t[i]=tmp[i-l+1];
	for(auto id:upd) update(id,-1);
	return ans;
}
int solve(void) {
	int tans=0;
	ffor(i,1,m) {
		tot=0;
		ffor(j,1,n) {
			int id=0;
			ffor(x,1,m) if(x!=i) id++,c[id][j]=a[i][j]-a[x][j];
			if(m==3) c[3][j]=0;
			t[++tot]={-c[1][j],-c[2][j],-c[3][j],j,1};
			if(i>=2) t[tot].x--;if(i>=3) t[tot].y--;if(i>=4) t[tot].z--;
		}
		ffor(j,1,n) t[++tot]={c[1][j],c[2][j],c[3][j],j,0};
		lcnt=0; ffor(j,1,tot) lsh[++lcnt]=t[j].z; sort(lsh+1,lsh+lcnt+1),lcnt=unique(lsh+1,lsh+lcnt+1)-lsh-1;
		ffor(j,1,tot) t[j].z=lower_bound(lsh+1,lsh+lcnt+1,t[j].z)-lsh;
		sort(t+1,t+tot+1,[](INFO A,INFO B){if(A.x!=B.x) return A.x<B.x;return A.op<B.op;});
		tans+=cdq(1,tot,i);
	}
	return tans;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>m>>n;
	ffor(i,1,m) ffor(j,1,n) cin>>a[i][j];
	if(m==2) {
		int ans=0;
		ffor(i,1,n) ans+=2*n*(a[1][i]+a[2][i]);
		return cout<<ans,0;
	}
	ans=solve();
	ffor(i,1,m) ffor(j,1,n) a[i][j]=-a[i][j];
	ans-=solve(),cout<<ans*2;
	return 0;
}
```
