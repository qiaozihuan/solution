有了一种目前题解区没有的做法，记录一下，思路来自 @[wsptrNO1](https://www.luogu.com.cn/user/1490438)。

## 题意转化

首先，我们可以对题目进行转化，我们可以建出一个 $3n$ 长的序列：对于每一个点 $u$，我们裂出三个点 $u_0$，$u_1$，$u_2$，分别在遍历左右子树前、遍历完左子树、遍历完右子树时加入，对应前序遍历、中序遍历、后序遍历。如样例我们可以建出：$1_0 3_0 5_0 5_1 5_2 3_1 2_0 2_1 2_2 3_2 1_1 4_0 4_1 4_2 1_2$。（其实就是类似欧拉序的东西，确实可以做到欧拉序，但那样要特殊处理，比较麻烦）。然后你就会发现，若设点 $u$ 目前状态为 $x$，并赋 $u_{x+1}$ 在该序列上的位置点权为 $1$，则 $u$ 的答案就是 $u_{x+1}$ 在该序列上的前缀权值之和。

因此，我们可以将题目转化为：点 $u$ 被裂成三个点，$u_x = 3 \times u+x-2$（下文 $u$ 均指裂完后 $u_x$ 的编号），有两个排列 $1$ 和 $2$，分别对应修改与查询，二者共用点，点有点权。$id_u$ 为 $u$ 在修改/查询序列对应的位置，$xl_i$ 为该位置对应哪个 $u$。$xl2$ 即上文提到的，我们可以一遍 dfs 求出，$xl1={1_0 2_0 3_0...n_0 1_1...n_1 1_2..n_2}$。修改即赋值 $xl1_{[l + x \times n,r + x\times n]}$ 的点权为 $1$，赋值 $xl1_{[l+p \times n,r+p \times n]}$ 为 $0$。（$x$ 为原 $x+1$，$p\ne x$）。查询即查 $xl2_{[1,id2[x]]}$ 点权和。人话就是在一个排列上区间赋值，一个排列上区间求和。

## 数据结构

考虑使用数据结构维护这件事情，可以使用分块。建立一个映射数组 $dy$，将其按 $id1$ 排序，然后在块内按 $id2$ 排序，维护块内前缀和 $s$。修改就是整块打 tag，散块遍历每个元素暴力改，并重构 $s$。查询时遍历所有块，二分找到第一个满足 $id2_i \le id2_{u_x}$ 的位置，累计其前缀和/标记。

现在我们便有了一个 $O(m \sqrt n \log n)$ 的算法，瓶颈在于查询。

考虑优化，优化来自 @[yangzichen1203](https://www.luogu.com.cn/user/735509)，他的 GPT 说可以用一种叫分散层叠的高级算法优化掉 $\log n$ 并做到线性空间，但我不会，所以可以花 $O(n \sqrt n)$ 的空间预处理每个块内二分结果，于是便做完了，时空复杂度均为 $O(n \sqrt n)$。

## 卡常建议
有可能你的代码写得不优秀被卡常了，讲点有用的卡常建议：

- 注意缓存，预处理二分结果的数组可以把块编号放后面，这样查询时就是连续的，预处理也相应调整。

- 调调块长，整块改常数比较小，可以块长调小点。

- 使用 `int8_t`，`uint16_t`。

- 求助 AI。
## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ull unsigned long long
#define uint unsigned int
// #define int ll
const int N=3e5+100,MOD=998244353,inf=1e9,B=400;
namespace fio{
	const int SZ=1<<20;
	const double eps=1e-10;
	char buf[SZ],*bgi=buf,*edn=buf,out[SZ],*ot=out;
	int num[100],ln,pjz[15]={1,10,100,1000,10000,100000,1000000,10000000,100000000,1000000000};
	int gc(){return (bgi==edn&&buf==(edn=(bgi=buf)+fread(buf,1,SZ,stdin))?EOF:*bgi++);}
	void flush(){fwrite(out,1,ot-out,stdout),ot=out;}
	void pc(char x){ot-out==SZ?flush():void(),*ot++=x;}
	struct A{
		A &operator >> (unsigned long long &x){
			x=0;char c=gc();
			while(!isdigit(c))c=gc();
			while(isdigit(c))x=(x<<3)+(x<<1)+(c-'0'),c=gc();
			return *this;
		}
		A &operator >> (int &x){
			x=0;char c=gc();int f=1;
			while(!isdigit(c))c=='-'?f=-1:f=1,c=gc();
			while(isdigit(c))x=(x<<3)+(x<<1)+(c-'0'),c=gc();
			x*=f;
			return *this;
		}
		A &operator >> (double &x){
			x=0;char c=gc();int f=1;double jz=0.1;
			while(!isdigit(c))c=='-'?f=-1:f=1,c=gc();
			while(isdigit(c))x=x*10+(c-'0'),c=gc();
			if(c=='.'&&(c=gc()))
				while(isdigit(c))x+=jz*(c-'0'),c=gc(),jz*=0.1;
			x*=f;
			return *this;
		}
		A &operator >> (char &x){
			x=gc();while(x==' '||x=='\n'||x=='\r')x=gc();
			return *this;
		}
		A &operator >> (char *x){
			*x=gc();while(*x==' '||*x=='\n'||*x=='\r')*x=gc();
			while(!(*x==' '||*x=='\n'||*x=='\r'))*++x=gc();
			*x='\0';
			return *this;
		}
	}fin;
	struct B{
		~B(){flush();}
		B &operator << (long long x){
			if(x<0)pc('-'),x=-x;
			ln=0;
			if(!x)num[++ln]=0;
			while(x)num[++ln]=x%10,x/=10;
			while(ln)pc(num[ln]+'0'),ln--;
			return *this;
		}
		B &operator << (int x){
			if(x<0)pc('-'),x=-x;
			ln=0;
			if(!x)num[++ln]=0;
			while(x)num[++ln]=x%10,x/=10;
			while(ln)pc(num[ln]+'0'),ln--;
			return *this;
		}
		B &operator << (const char x){pc(x);return *this;}
		B &operator << (const char *x){while(*x!='\0')pc(*x++);return *this;}
		B &operator << (const string &x){for(char c:x)pc(c);return *this;}
	}fout;
	void double_wr(double x,int p){
		if(x<0)pc('-'),x=-x;
		long long y=(x*pjz[p]+0.5);
		long long z=y%pjz[p];y/=pjz[p];
		fout<<y;
		pc('.');
		for(int i=p;i>=1;i--)pc('0'+(z/pjz[i-1])%10);
	}
}
using fio::fin;
using fio::fout;
using fio::double_wr;
int n,m;
int8_t a[N];
int s[N];
int8_t ftag[N/B+10];
int kid[N],kl[N/B+10],kr[N/B+10];
int dy[N],dy2[N];
int son[N][2];
int id1[N],id2[N],sjc;
uint16_t pre_rf[N][N/B+1];
inline void fz(int l,int r,int z){
	if(kid[l]==kid[r]){
		int id=kid[l],ft=ftag[id];ftag[id]=-1;
		for(int i=kl[id];i<=kr[id];i++){
			int idx=dy[i],i1=id1[idx];
			if(l<=i1&&i1<=r)a[idx]=z;
			else if(ft!=-1)a[idx]=ft;
			s[i]=a[idx];
			if(i!=kl[id])s[i]+=s[i-1];
		}
		return;
	}
	int id=kid[l],ft=ftag[id];ftag[id]=-1;
	for(int i=kl[id];i<=kr[id];i++){
		int idx=dy[i],i1=id1[idx];
		if(l<=i1&&i1<=r)a[idx]=z;
		else if(ft!=-1)a[idx]=ft;
		s[i]=a[idx];
		if(i!=kl[id])s[i]+=s[i-1];
	}
	id=kid[r],ft=ftag[id];ftag[id]=-1;
	for(int i=kl[id];i<=kr[id];i++){
		int idx=dy[i],i1=id1[idx];
		if(l<=i1&&i1<=r)a[idx]=z;
		else if(ft!=-1)a[idx]=ft;
		s[i]=a[idx];
		if(i!=kl[id])s[i]+=s[i-1];
	}
	l=kid[l]+1,r=kid[r]-1;
	for(int i=l;i<=r;i++){
		ftag[i]=z;
	}
	return;
}
inline int cx(int r){
	int sum=0;
	uint16_t* now=pre_rf[r];
	for(int i=1;i<=kid[n];i++){
		int y=now[i];
		if(y==0)continue;
		if(ftag[i]==-1)sum+=s[y+kl[i]-1];
		else sum+=ftag[i]*y;
	}
	return sum;
}
inline int qry(int x){
	return (ftag[kid[id1[x]]]==-1?a[x]:ftag[kid[id1[x]]]);
}
inline int bh(int u,int b){
	return u*3+b-2;
}
inline void dfs(int u){
	if(!u)return;
	id2[bh(u,0)]=++sjc;
	dfs(son[u][0]);
	id2[bh(u,1)]=++sjc;
	dfs(son[u][1]);
	id2[bh(u,2)]=++sjc;
}
inline int get(int u){
	for(int i=0;i<=2;i++){
		if(qry(bh(u,i))==1){
			return bh(u,i);
		}
	}
	return 0;
}
int main(){
	fin>>n>>m;
	for(int i=1;i<=n;i++){
		fin>>son[i][0]>>son[i][1];
	}
	sjc=0;
	dfs(1);
	for(int i=1;i<=n;i++)a[bh(i,0)]=1;
	sjc=0;
	for(int i=0;i<=2;i++){
		for(int j=1;j<=n;j++){
			id1[bh(j,i)]=++sjc;
		}
	}
	n*=3;
	for(int i=1;i<=n;i++){
		kid[i]=(i-1)/B+1;
		if(kl[kid[i]]==0)kl[kid[i]]=i,ftag[kid[i]]=-1;
		kr[kid[i]]=i;
		dy[i]=i;
	}
	sort(dy+1,dy+1+n,[&](int i,int j){return id1[i]<id1[j];});
	for(int i=1;i<=kid[n];i++){
		sort(dy+kl[i],dy+kr[i]+1,[&](int i,int j){return id2[i]<id2[j];});
		for(int j=kl[i];j<=kr[i];j++){
			s[j]=a[dy[j]];
			dy2[j]=id2[dy[j]];
			if(j!=kl[i])s[j]+=s[j-1];
		}
	}
	for(int j=1;j<=n;j++){
		uint16_t* lst=pre_rf[j-1];
		uint16_t* now=pre_rf[j];
		for(int i=1;i<=kid[n];i++){
			uint16_t px=lst[i];
			if(px<kr[i]-kl[i]+1&&dy2[px+kl[i]]<=j)px++;
			now[i]=px;
		}
	}
	while(m--){
		int op;
		fin>>op;
		if(op==1){
			int l,r,x;
			fin>>l>>r>>x;x++;
			for(int i=0;i<=2;i++){
				if(x==i)fz(id1[bh(l,i)],id1[bh(r,i)],1);
				else fz(id1[bh(l,i)],id1[bh(r,i)],0);
			}
		}else{
			int u;
			fin>>u;
			fout<<cx(id2[get(u)])<<'\n';
		}
	}
	return 0;
}
/*
g++ -std=c++14 -Wall -O2 -o a a.cpp
time ./a < a.in > a.out
*/

```
