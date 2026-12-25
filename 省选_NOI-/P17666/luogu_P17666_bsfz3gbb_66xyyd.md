## 题意

你有若干个人，每个人有智力 $m_i$ 和协作值 $z_i$，站在坐标 $x_i$ 上。

有 $q$ 次独立的询问，每次询问：选择若干个人，使得 $\sum m_i \ge s_j,\min(z_i)\ge t_j$，求每个人到坐标 $y_j$ 距离的最大值的最小值。无解为 $-1$。

每个人有参数 $c_i,a_i$，你可以在任意时刻进行任意次操作，使得 $z_i\leftarrow z_i+a_i,m_i \leftarrow \lfloor\frac{m_i}{c_i}\rfloor$。

## 题解

首先每个人的贡献非负，一定有答案是取到包含 $y_j$ 的一段区间的。二分答案，转为判定区间 $[l,r]$ 中的人能否完成任务。怎么选区间也不能完成任务就是无解。

因为协作值要取最小值，所以每个人的协作值一定要大于等于 $t_j$。

离线询问，按 $t_j$ 升序排序，把协作值看作时间。我们肯定希望每个人只在协作值刚好不满足要求时操作一次，所以第 $i$ 个人应该在 $z_i+1$ 时操作一次，$z_i+a_i+1$ 时操作一次，$z_i+2a_i+1$ 时操作一次，以此类推，大概就是必须操作了才操作。将这些操作序列插入到询问序列中统一处理。注意同时间操作在前。

一次操作的贡献形如单点加智力值，刚好询问也是问区间智力值的和，用树状数组即可。坐标记得离散化。

时间复杂度 $O((n+q)\log n\log V)$。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,q;
int xs[100001],scnt=0;
int x[100001],m[100001],z[100001],c[100001],a[100001],ans[100001];
long long c1[100001];
int lowbit(int x){
	return x&(-x);
}
void upd(int id,int v){
	while(id<=scnt){
		c1[id]+=v;
		id+=lowbit(id);
	}
}
long long query(int id){
	auto res=0ll;
	while(id){
		res+=c1[id];
		id-=lowbit(id);
	}
	return res;
}
struct node{
	int type;//0 修改 1 查询
	int id;
	int y;
	long long s,t;
};
vector<node> qs;
long long check(int l,int r){
	l=lower_bound(xs+1,xs+scnt+1,l)-xs,r=upper_bound(xs+1,xs+scnt+1,r)-xs-1;
	return query(r)-query(l-1);
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cin >> n >> q;
	for(int i=1;i<=n;i++){
		cin >> x[i];
		xs[++scnt]=x[i];
	}
	sort(xs+1,xs+scnt+1);
	scnt=unique(xs+1,xs+scnt+1)-(xs+1);
	for(int i=1;i<=n;i++){
		x[i]=lower_bound(xs+1,xs+scnt+1,x[i])-xs;
	}
	for(int i=1;i<=n;i++){
		cin >> m[i];
	}
	for(int i=1;i<=n;i++){
		cin >> z[i];
	}
	for(int i=1;i<=n;i++){
		cin >> c[i];
	}
	for(int i=1;i<=n;i++){
		cin >> a[i];
		upd(x[i],m[i]);
		if(c[i]==1)	continue;
		while(m[i]){
			qs.push_back({0,x[i],0,m[i]/c[i]-m[i],z[i]+1});
			m[i]/=c[i],z[i]+=a[i];
		}
	}
	for(int i=1;i<=q;i++){
		int y;
		long long s,t;
		cin >> y >> s >> t;
		qs.push_back({1,i,y,s,t});
	}
	sort(qs.begin(),qs.end(),[](const node &x,const node &y){
		if(x.t!=y.t)	return x.t<y.t;
		return x.type<y.type;
	});
	for(auto &[type,id,y,s,t]:qs){
		if(type==0){
			upd(id,s);
			continue;
		}
		int ll=0,rr=1e9;
		while(ll<rr){
			int mid=(ll+rr)>>1;
			if(check(y-mid,y+mid)>=s){
				rr=mid;
			} else{
				ll=mid+1;
			}
		}
		ans[id]=(check(y-rr,y+rr)>=s?rr:-1);
	}
	for(int i=1;i<=q;i++){
		cout << ans[i] << '\n';
	}
	return 0;
}
```
