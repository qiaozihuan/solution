~~建议缩短时限，因为我没卡常就跑进一秒了。~~

## 思路
考虑分块，记块长为 $B$。

对于修改操作，散块暴力重构，整块直接打懒标记 $O(\frac{n}{B})$，比较简单。

然后我们来处理查询操作，散块暴力算，看到整块。\
假设当前我们已经处理了块前的一部分序列，得到当前的前缀最小值 $mn$ 和最大值 $mx$。\
我们维护块内前缀最小值 $pmn$ 和最大值 $pmx$。\
对于一个位置 $i$，$mn=\min(mn,pmn_i),mx=\max(mx,pmx_i)$。\
因为 $pmn$ 单调不增，$pmx$ 单调不减，所以我们可以把 $mn,mx$ 在块内的变化过程分成三段。\
定义 $p_1$ 为最后一个满足 $pmn_i > mn$ 的位置，$p_2$ 为最后一个满足 $pmx_i < mx$ 的位置。\
$p_1,p_2$ 的查找可以用二分 $O(\log B)$ 得到。\
然后就可以分情况拆贡献了：
1. $1 \le i \le \min(p_1, p_2)$ 时，$mn,mx$ 保持不变，贡献为 $len \times mn \times mx$（$len$ 为满足条件的区间长度）。
2. $ \min(p_1, p_2) < i \le \max(p_1, p_2)$ 时，其中一个前缀变成块内值，另一个不变。
   - 若 $p_1 < p_2$：此时 $mn$ 随 $pmn$ 变化，贡献为 $\sum pmn_i \times mx$，我们维护 $pmn$ 的前缀和就可以 $O(1)$ 计算。
   - 若 $p_1 > p_2$：同理，$mx$ 随 $pmx$ 变化，贡献为 $\sum pmx_i \times mn$，我们维护 $pmx$ 的前缀和就可以 $O(1)$ 计算。
3. $ \max(p_1, p_2) < i \le B$ 时，$mn,mx$ 均随 $pmn,pmx$ 改变，贡献为 $\sum (pmn_i \times pmx_i)$，我们维护 $pmn_i \times pmx_i$ 的前缀和也能 $O(1)$ 得到答案。

单次查询最多 $\frac{n}{B}$ 个整块，所以我们就做到了 $O(\frac{n \log B}{B})$。

因为我们在块内维护的都可以线性处理，所以预处理是 $O(n)$ 的，修改时散块暴力重构是 $O(B)$ 的。\
最后再把懒标记放入贡献，注意一下标记的优先级，这道题解决了。

修改总复杂度 $O(nB+\frac{n^2}{B})$，查询总复杂度 $O(nB + \frac{n^2 \log B}{B})$。\
取 $B = \sqrt n$，复杂度为 $O(n \sqrt{n \log n})$。\
在代码实现时可以将 $B$ 开的稍微大一点，能跑得更快。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define int long long
using namespace std;
const int N=2e5+5;
const ull inf=4e18;
const int B=800;//块长 
const int S=300;//块数 
int n,q,a[N],s,block[N],st[S],ed[S];
ull ans;
struct node{int m1,m2;ull sum;};
struct BLOCK{
	int a[B+5],mn[B+5],mx[B+5];//原值，pmn，pmx 
	int summn[B+5],summx[B+5];//pmn 的前缀和，pmx 的前缀和 
	int f,v,tag,siz;//是否覆盖，覆盖的值，加法懒标记，本块长度 
	ull sum[B+5];// pmn*pmx 的前缀和  
	
	void build(){//建块 
		summn[1]=summx[1]=mn[1]=mx[1]=a[1];
		sum[1]=(ull)mn[1]*mx[1];
		for(int i=2;i<=siz;i++){
			mn[i]=min(mn[i-1],a[i]);
			mx[i]=max(mx[i-1],a[i]);
			summn[i]=summn[i-1]+mn[i];
			summx[i]=summx[i-1]+mx[i];
			sum[i]=sum[i-1]+(ull)mn[i]*mx[i];
		}
	}
	
	void add(int z){//整块加 
		if(f) v+=z;
		else tag+=z;
	}
	
	void change(int z){//整块覆盖 
		f=1;tag=0;v=z;
	}
	
	void push_down(){//暴力前下传标记 
		if(f) for(int i=1;i<=siz;i++) a[i]=v;
		if(tag!=0) for(int i=1;i<=siz;i++) a[i]+=tag;
		f=tag=0;
	}
	
	int qsmn(int l,int r){return summn[r]-summn[l-1];}//查区间 pmn 和 
	int qsmx(int l,int r){return summx[r]-summx[l-1];}//查区间 pmx 和 
	ull qsum(int l,int r){return sum[r]-sum[l-1];}//查区间 pmn*pmx 和 
	
	node query(int m1,int m2){
		if(f){//有覆盖直接算 
			m1=min(m1,v);m2=max(m2,v);
			return {m1,m2,(ull)siz*m1*m2};
		}
		int tmn=m1-tag,tmx=m2-tag,l=1,r=siz,pos=siz+1,p1,p2;
		ull sum=0;
		
		while(l<=r){//二分找 p1 
			int mid=(l+r)>>1;
			if(mn[mid]<=tmn) r=mid-1,pos=mid;
			else l=mid+1;
		}p1=pos-1;
		
		l=1,r=siz,pos=siz+1;
		while(l<=r){//二分找 p2
			int mid=(l+r)>>1;
			if(mx[mid]>=tmx) r=mid-1,pos=mid;
			else l=mid+1;
		}p2=pos-1;
		
		int l1=1,r1=min(p1,p2);
		if(l1<=r1) sum+=(r1-l1+1)*(ull)m1*m2;//贡献1 
		
		//贡献2 
		if(p1<p2){
			int l2=p1+1,r2=p2;
			sum+=(ull)m2*(qsmn(l2,r2)+(ull)tag*(r2-l2+1));
		}
		if(p2<p1){
			int l2=p2+1,r2=p1;
			sum+=(ull)m1*(qsmx(l2,r2)+(ull)tag*(r2-l2+1));
		}
		
		int l3=max(p1,p2)+1,r3=siz;
		if(l3<=r3) sum+=qsum(l3,r3)+tag*(ull)(qsmn(l3,r3)+qsmx(l3,r3)+(ull)tag*(r3-l3+1));//贡献3 
		
		m1=min(m1,mn[siz]+tag);m2=max(m2,mx[siz]+tag);//更新 mn,mx的值 
		return {m1,m2,sum};
	}
}g[S];

void add(int l,int r,int v){//区间加 
	int bl=block[l],br=block[r];
	if(bl==br){
		g[bl].push_down();//下传标记 
		for(int i=l;i<=r;i++) g[bl].a[i-st[bl]+1]+=v;//散块暴力 
		g[bl].build();//重构块 
	}else{
		g[bl].push_down();g[br].push_down();//下传标记 
		for(int i=l;i<=ed[bl];i++) g[bl].a[i-st[bl]+1]+=v;//左散块暴力 
		for(int i=st[br];i<=r;i++) g[br].a[i-st[br]+1]+=v;//右散块暴力 
		g[bl].build();g[br].build(); 
		
		for(int i=bl+1;i<=br-1;i++) g[i].add(v);//整块打标记 
	}
}

void change(int l,int r,int v){//区间覆盖 
	int bl=block[l],br=block[r];
	if(bl==br){
		g[bl].push_down();//下传标记 
		for(int i=l;i<=r;i++) g[bl].a[i-st[bl]+1]=v;//散块暴力 
		g[bl].build();//重构块
	}else{
		g[bl].push_down();g[br].push_down();//下传标记 
		for(int i=l;i<=ed[bl];i++) g[bl].a[i-st[bl]+1]=v;//左散块暴力 
		for(int i=st[br];i<=r;i++) g[br].a[i-st[br]+1]=v;//右散块暴力 
		g[bl].build();g[br].build();//重构块
		
		for(int i=bl+1;i<=br-1;i++) g[i].change(v);//整块打标记 
	}
}

ull query(int l,int r){//区间查询 
	ull m1=inf,m2=0;ans=0;
	int bl=block[l],br=block[r];
	if(bl==br){
		for(int i=l;i<=r;i++){//散块暴力 
			ull x=(!g[bl].f?g[bl].a[i-st[bl]+1]+g[bl].tag:g[bl].v);
			m1=min(m1,x);m2=max(m2,x);ans+=m1*m2;
		}
	}else{
		for(int i=l;i<=ed[bl];i++){//左散块暴力 
			ull x=(!g[bl].f?g[bl].a[i-st[bl]+1]+g[bl].tag:g[bl].v);
			m1=min(m1,x);m2=max(m2,x);ans+=m1*m2;
		}
		
		for(int i=bl+1;i<=br-1;i++){//整块 
			node res=g[i].query(m1,m2);
			m1=res.m1;m2=res.m2;ans+=res.sum;
		}
		
		for(int i=st[br];i<=r;i++){//右散块暴力 
			ull x=(!g[br].f?g[br].a[i-st[br]+1]+g[br].tag:g[br].v);
			m1=min(m1,x);m2=max(m2,x);ans+=m1*m2;
		}
	}
	return ans;
}

signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n >> q;s=(n-1)/B+1;
	for(int i=1;i<=n;i++){ 
		cin >> a[i];
		block[i]=(i-1)/B+1;
		if(!st[block[i]])st[block[i]]=i;
		ed[block[i]]=i;
	}
	
	for(int i=1;i<=s;i++){//预处理 
		g[i].siz=ed[i]-st[i]+1;
		for(int j=st[i];j<=ed[i];j++) g[i].a[j-st[i]+1]=a[j];
		g[i].build();
	}
	
	while(q--){
		int op,l,r,v;
		cin >> op >> l >> r;
		if(op==1) cin >> v,add(l,r,v);
		if(op==2) cin >> v,change(l,r,v);
		if(op==3) cout << query(l,r) << '\n';
	}
	return 0;
}
```


:::
