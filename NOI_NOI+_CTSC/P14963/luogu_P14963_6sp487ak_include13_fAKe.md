xzy_sf 的神仙随机化题。

## 思路

看到这个操作模型很容易想到 [P9753 [CSP-S 2023] 消消乐](https://www.luogu.com.cn/problem/P9753)的栈哈希的做法，据说 xzy_sf 初二时参加 CSP-S 2023 就凭这个思路斩获 $50$ 分拿到了 S1。

容易想到**随机异或哈希**。对所有的数赋随机值。如果一段区间里的数的值的异或和为 $0$ 则可以删空。

但是这样是**必要不充分的**（我们不考虑哈希碰撞的问题）。比如说 `1 2 1 2` 就无法被正确判断。

所以考虑一种奇怪的哈希方式，满足：

- **不满足**交换律。
- **满足**结合律。
- **平方**为**单位元**。

容易想到以下的矩阵：

$$\begin{pmatrix}
 a & \frac{1-a^2}{b}\\
 b & -a
\end{pmatrix}$$

其中对于相同的数，对应的 $a$ 相同，对应的 $b$ 相同。对于不同的数，对应的 $a$ 不同，对应的 $b$ 不同。可以用随机出每一个数对应的 $a$ 值、$b$ 值。

然后就将判断区间是否同构（指能够做到相同）变成了判断区间矩阵乘法的积是否相等。

线段树维护矩阵乘法的结果即可。

时间复杂度 $O(n\log n)$。为什么我只能把 pair 套 pair 当矩阵用？

献上巨丑无比的 6.77KB 代码：

```cpp
#include<bits/stdc++.h>
#define int long long
#define mp(a,b) make_pair(a,b)
using namespace std;

inline int read(){
	int a=0,b=1;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-')	b=-1;
		c=getchar();
	}
	while(isdigit(c)){
		a=(a<<1)+(a<<3)+(c-'0');
		c=getchar();
	}
	return a*b;
} 
inline void write(int x){
	if(x<0)	putchar('-'),x=-x;
	if(x>=10)	write(x/10);
	putchar(x%10+48);
}
inline void write1(int x){
	write(x),putchar(' ');
}
inline void write2(int x){
	write(x),putchar('\n');
}

const int N=5*114514;
const int mod=998244353;
inline int qpow(int x,int y){
	if(y==0)	return 1;
	if(y==1)	return x;
	int ret=qpow(x,y/2);
	ret=ret*ret%mod;
	if(y&1)	ret=ret*x%mod;
	return ret;
}
inline int inv(int x){
	return qpow(x,mod-2);
}
int n,m;
int a_[N],b_[N];

struct node{
	int l,r,r1,r2,r3,r4;	//ret1234 
}tree1[N*4],tree2[N*4];

void pushup1(int id){
	tree1[id].r1=tree1[id*2].r1*tree1[id*2+1].r1+tree1[id*2].r2*tree1[id*2+1].r3;
	tree1[id].r2=tree1[id*2].r1*tree1[id*2+1].r2+tree1[id*2].r2*tree1[id*2+1].r4;
	tree1[id].r3=tree1[id*2].r3*tree1[id*2+1].r1+tree1[id*2].r4*tree1[id*2+1].r3;
	tree1[id].r4=tree1[id*2].r3*tree1[id*2+1].r2+tree1[id*2].r4*tree1[id*2+1].r4;
	tree1[id].r1%=mod,tree1[id].r2%=mod,tree1[id].r3%=mod,tree1[id].r4%=mod;
}
void build1(int id,int l,int r){
	tree1[id].l=l,tree1[id].r=r;
	if(l==r){
		int _=read();
		tree1[id].r1=a_[_],tree1[id].r2=(1-a_[_]*a_[_]%mod+mod)%mod*inv(b_[_])%mod,tree1[id].r3=b_[_],tree1[id].r4=mod-a_[_];
//		cout<<"Build1"<<' '<<l<<' '<<r<<' '<<tree1[id].r1<<' '<<tree1[id].r2<<' '<<tree1[id].r3<<' '<<tree1[id].r4<<endl;
		return;
	}
	int mid=l+r>>1;
	build1(id*2,l,mid),build1(id*2+1,mid+1,r);
	pushup1(id);
//	cout<<"Build1"<<' '<<l<<' '<<r<<' '<<tree1[id].r1<<' '<<tree1[id].r2<<' '<<tree1[id].r3<<' '<<tree1[id].r4<<endl;
}
pair<pair<int,int>,pair<int,int> > query1(int id,int l,int r){
	int l1=tree1[id].l,r1=tree1[id].r;
	if(l1>=l&&r1<=r){
//		cout<<"Query1!"<<' '<<id<<' '<<l1<<' '<<r1<<'|'<<tree1[id].r1<<' '<<tree1[id].r2<<' '<<tree1[id].r3<<' '<<tree1[id].r4<<endl;
		return mp(mp(tree1[id].r1,tree1[id].r2),mp(tree1[id].r3,tree1[id].r4));
	}
	int mid=l1+r1>>1;
	if(r<=mid){
		return query1(id*2,l,r);
	}
	if(l>mid){
		return query1(id*2+1,l,r);
	}
	pair<pair<int,int>,pair<int,int> > _1=query1(id*2,l,r);
	pair<pair<int,int>,pair<int,int> > _2=query1(id*2+1,l,r);
//	int r1,r2,r3,r4;
	int _1_1=_1.first.first,_1_2=_1.first.second,_1_3=_1.second.first,_1_4=_1.second.second;
	int _2_1=_2.first.first,_2_2=_2.first.second,_2_3=_2.second.first,_2_4=_2.second.second;
	int ret1=_1_1*_2_1+_1_2*_2_3,ret2=_1_1*_2_2+_1_2*_2_4,ret3=_1_3*_2_1+_1_4*_2_3,ret4=_1_3*_2_2+_1_4*_2_4;
	ret1%=mod,ret2%=mod,ret3%=mod,ret4%=mod;
//	cout<<"Query1"<<' '<<id<<' '<<l1<<' '<<r1<<'|'<<ret1<<' '<<ret2<<' '<<ret3<<' '<<ret4<<endl;
	return mp(mp(ret1%mod,ret2%mod),mp(ret3%mod,ret4%mod)); 
}
void modify1(int id,int x,int y){
	int l=tree1[id].l,r=tree1[id].r;
	if(l==r){
		int _=y;
		tree1[id].r1=a_[_],tree1[id].r2=(1-a_[_]*a_[_]%mod+mod)%mod*inv(b_[_])%mod,tree1[id].r3=b_[_],tree1[id].r4=mod-a_[_];
//		cout<<"Modify1!"<<' '<<tree1[id].r1<<' '<<tree1[id].r2<<' '<<tree1[id].r3<<' '<<tree1[id].r4<<endl;
		return;
	}
	int mid=l+r>>1;
	if(x<=mid)	modify1(id*2,x,y);
	else	modify1(id*2+1,x,y);
	pushup1(id);
//	cout<<"Modify1"<<' '<<tree1[id].r1<<' '<<tree1[id].r2<<' '<<tree1[id].r3<<' '<<tree1[id].r4<<endl;
} 

void pushup2(int id){
	tree2[id].r1=tree2[id*2].r1*tree2[id*2+1].r1+tree2[id*2].r2*tree2[id*2+1].r3;
	tree2[id].r2=tree2[id*2].r1*tree2[id*2+1].r2+tree2[id*2].r2*tree2[id*2+1].r4;
	tree2[id].r3=tree2[id*2].r3*tree2[id*2+1].r1+tree2[id*2].r4*tree2[id*2+1].r3;
	tree2[id].r4=tree2[id*2].r3*tree2[id*2+1].r2+tree2[id*2].r4*tree2[id*2+1].r4;
	tree2[id].r1%=mod,tree2[id].r2%=mod,tree2[id].r3%=mod,tree2[id].r4%=mod;
}
void build2(int id,int l,int r){
	tree2[id].l=l,tree2[id].r=r;
	if(l==r){
		int _=read();
		tree2[id].r1=a_[_],tree2[id].r2=(1-a_[_]*a_[_]%mod+mod)%mod*inv(b_[_])%mod,tree2[id].r3=b_[_],tree2[id].r4=mod-a_[_];
//		cout<<"Build2"<<' '<<l<<' '<<r<<' '<<tree2[id].r1<<' '<<tree2[id].r2<<' '<<tree2[id].r3<<' '<<tree2[id].r4<<endl;
		return;
	}
	int mid=l+r>>1;
	build2(id*2,l,mid),build2(id*2+1,mid+1,r);
	pushup2(id);
//	cout<<"Build2"<<' '<<l<<' '<<r<<' '<<tree2[id].r1<<' '<<tree2[id].r2<<' '<<tree2[id].r3<<' '<<tree2[id].r4<<endl;
}
pair<pair<int,int>,pair<int,int> > query2(int id,int l,int r){
	int l1=tree2[id].l,r1=tree2[id].r;
	if(l1>=l&&r1<=r){
//		cout<<"Query2!"<<' '<<id<<' '<<l1<<' '<<r1<<'|'<<tree2[id].r1<<' '<<tree2[id].r2<<' '<<tree2[id].r3<<' '<<tree2[id].r4<<endl;
		return mp(mp(tree2[id].r1,tree2[id].r2),mp(tree2[id].r3,tree2[id].r4));
	}
	int mid=l1+r1>>1;
	if(r<=mid){
		return query2(id*2,l,r);
	}
	if(l>mid){
		return query2(id*2+1,l,r);
	}
	pair<pair<int,int>,pair<int,int> > _1=query2(id*2,l,r);
	pair<pair<int,int>,pair<int,int> > _2=query2(id*2+1,l,r);
//	int r1,r2,r3,r4;
	int _1_1=_1.first.first,_1_2=_1.first.second,_1_3=_1.second.first,_1_4=_1.second.second;
	int _2_1=_2.first.first,_2_2=_2.first.second,_2_3=_2.second.first,_2_4=_2.second.second;
	int ret1=_1_1*_2_1+_1_2*_2_3,ret2=_1_1*_2_2+_1_2*_2_4,ret3=_1_3*_2_1+_1_4*_2_3,ret4=_1_3*_2_2+_1_4*_2_4;
	ret1%=mod,ret2%=mod,ret3%=mod,ret4%=mod;
//	cout<<"Query2"<<' '<<id<<' '<<l1<<' '<<r1<<'|'<<ret1<<' '<<ret2<<' '<<ret3<<' '<<ret4<<endl;
	return mp(mp(ret1%mod,ret2%mod),mp(ret3%mod,ret4%mod)); 
}
void modify2(int id,int x,int y){
	int l=tree2[id].l,r=tree2[id].r;
	if(l==r){
		int _=y;
		tree2[id].r1=a_[_],tree2[id].r2=(1-a_[_]*a_[_]%mod+mod)%mod*inv(b_[_])%mod,tree2[id].r3=b_[_],tree2[id].r4=mod-a_[_];
//		cout<<"Modify2!"<<' '<<tree2[id].r1<<' '<<tree2[id].r2<<' '<<tree2[id].r3<<' '<<tree2[id].r4<<endl;
		return;
	}
	int mid=l+r>>1;
	if(x<=mid)	modify2(id*2,x,y);
	else	modify2(id*2+1,x,y);
	pushup2(id);
//	cout<<"Modify2"<<' '<<tree2[id].r1<<' '<<tree2[id].r2<<' '<<tree2[id].r3<<' '<<tree2[id].r4<<endl;
} 

#undef int
int main(){
	#define int long long
	mt19937 rand(time(0));
	n=read(),m=read();
	for(int i=0;i<=500000;i++){
		a_[i]=rand()*17+rand(),b_[i]=rand()*17+rand();
		a_[i]%=mod,b_[i]%=mod;
//		cout<<'#'<<a_[i]<<' '<<b_[i]<<endl;
	}
	build1(1,1,n),build2(1,1,n);
	while(m--){
		int op=read();
		if(op==1){
			int l=read(),r=read(),l2=read(),r2=read();
			pair<pair<int,int>,pair<int,int> > R1=query1(1,l,r);
			pair<pair<int,int>,pair<int,int> > R2=query2(1,l2,r2);
			if(R1.first.first==R2.first.first&&R1.first.second==R2.first.second&&R1.second.first==R2.second.first&&R1.second.second==R2.second.second)	puts("Yes");
			else	puts("No");
		}
		else if(op==2){
			int x=read(),y=read();
			modify1(1,x,y);
		}
		else{
			int x=read(),y=read();
			modify2(1,x,y);
		}
	}
	putchar('\n');
	return 0;
}//一定要挽回罗琪钧的遗憾啊，一定会挽回罗琪钧的遗憾的！ 
```
