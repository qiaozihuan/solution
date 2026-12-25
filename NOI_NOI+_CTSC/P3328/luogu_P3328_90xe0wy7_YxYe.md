# P3328 [SDOI2015] 音质检测

## 写在前面

[题目传送门](https://www.luogu.com.cn/problem/P3328)

[博客食用效果更佳](https://www.luogu.com.cn/blog/YxYe/)

[第一次最优解且比别人快将近一半：2023/9/18](https://www.luogu.com.cn/record/125141291)

## 题意

题意比较清晰易懂，这里就不说了。

1. 看到要求这么大的范围的数列 $F$，立刻想到用矩阵快速幂处理。

2. 看到有多次询问，很容易想到用线段树维护操作。

**所以本题算法为矩阵快速幂 + 线段树！**

显然我们可以用矩阵快速幂求出初始状态：原数组 $a$ 中所有的答案 $F[a[i]\pm 1]$。

而矩阵快速幂可以通过系数转移，那么我们可以维护系数 $sum$，然后通过对 $sum$ 的操作求出答案。

对于每一次操作，相当于一次偏移 $\pm 1$，故对于每个位置的数据 $data$，我们可以将 $F[i],F[i+1],F[i+2]$ 的答案统统记录，这样就可以往前/后推出答案了：

- 偏移 $+1$：$Data[i+2]=Data[i+1]+a\times Data[i]+b\times sum[i+1]$。

- 偏移 $-1$：$Data[i-1]=(Data[i+1]-Data[i]-b\times sum[i-1])\div a$。

因为答案求的是 $F[x\pm 1]$ 的乘积，所以 $a[i]\pm 1$ 两个位置的数据都要记录！

## 细节

1. 十年OI一场空，不开 long long 见祖宗。

2. 注意边界！注意边界！注意边界！

3. 洛谷卡的时空限制比较紧，注意常数和冗余空间。

4. 快速幂每次的乘数要预处理，不然会 T 飞！

5. $a=0$ 要特判，因为除数不能为 $0$！

6. 代码要简洁，不然会像我一样调了半天。

## 代码

有亿点长

```cpp
#include<iostream>
#include<cstdio>
#include<cstring>
#include<algorithm>
#include<cmath>
#include<vector>
#include<stack>
#include<queue>
#define ll long long
#define db double
#define fo(i,tr,b) for(int i=(tr);i<=(b);i++)
#define fp(i,tr,b) for(int i=(tr);i<(b);i++)
#define de(i,tr,b) for(int i=(tr);i>=(b);i--)
#define fs(i,u) for(int i=head[u];i;i=nxt[i])
#define pii pair<int, int>
#define pdd pair<db,db>
#define pb push_back
#define fir first
#define sec second
#define ls (now<<1)
#define rs (now<<1|1)
#define mid ((l+r)>>1)
#define lowbit(x) (x&(-x))
using namespace std;
inline ll read(){
    ll x=0,f=1;char ch=getchar();
    while(!isdigit(ch)){
        if(ch=='-')f=-1;
        ch=getchar();
    }
    while(isdigit(ch)){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x*f;
}
const int maxn=3e5+10;
const int mod=1e9+7;
int n,m;
ll a0,b0,inv,f[maxn][4];
struct matrix{
	ll a[5][5];
	matrix(){
		memset(a,0,sizeof(a));
	}
	ll *operator[](int x){
		return a[x];
	}
}I,F0,dF,F,X[32];
matrix operator *(const matrix &A,const matrix &B){//矩阵乘法
	matrix C;
    fo(i,1,3){
        fo(j,1,3){
            fo(k,1,3){
                (C[i][j]+=A.a[i][k]*B.a[k][j])%=mod;
            }
        }
    }
    return C;
}
matrix mpow(ll y){//矩阵快速幂
	matrix ret=I;
	for(int i=1;y;y>>=1,i++)if(y&1)ret=ret*X[i];
	return ret;
}
ll fpow(ll x,ll y){//快速幂
	ll ret=1;
	for(;y;y>>=1,x=(x*x)%mod)if(y&1)ret=(ret*x)%mod;
	return ret;
}
void init(){//矩阵快速幂预处理
	inv=fpow(a0,mod-2);
	fo(i,1,3)I[i][i]=1;
	F0[1][1]=2;
	F0[1][2]=F0[1][3]=1;
	dF[1][1]=dF[1][2]=dF[3][3]=1;
	dF[2][1]=a0;
	dF[3][1]=b0;
	fp(i,1,32){
		X[i]=dF;
		dF=dF*dF;
	}
	fo(i,1,n){
		f[i][0]=read();
		F=F0*mpow(f[i][0]-2);
		f[i][1]=F[1][2];
		f[i][2]=F[1][1];
		f[i][3]=(f[i][2]+f[i][1]*a0%mod+b0)%mod;
	}
}
struct Seg{
	ll sum[3][4],data[4][4];
	int lz[3];
}tr[maxn<<2];
void pushup(int now){//上传数据
	fo(i,1,3){
		fo(j,1,3){
			tr[now].data[i][j]=(tr[ls].data[i][j]+tr[rs].data[i][j])%mod;
		}
	}
	fo(i,1,2){
		fo(j,1,3){
			tr[now].sum[i][j]=(tr[ls].sum[i][j]+tr[rs].sum[i][j])%mod;
		}
	}
}
void add(int now,int l,int r,int x){//偏移+1的懒标记
	fo(i,1,2)tr[now].sum[x][i]=tr[now].sum[x][i+1];
	tr[now].sum[x][3]=(tr[now].sum[x][2]+a0*tr[now].sum[x][1]%mod+b0*(r-l+1)%mod)%mod;
	if(x==1){
		fo(i,1,2){
			fo(j,1,3){
				tr[now].data[i][j]=tr[now].data[i+1][j];
			}
		}
		fo(i,1,3){
			tr[now].data[3][i]=(tr[now].data[2][i]+a0*tr[now].data[1][i]%mod+b0*tr[now].sum[2][i]%mod)%mod;
		}
	}else{
		fo(i,1,3){
			fo(j,1,2){
				tr[now].data[i][j]=tr[now].data[i][j+1];
			}
		}
		fo(i,1,3){
			tr[now].data[i][3]=(tr[now].data[i][2]+a0*tr[now].data[i][1]%mod+b0*tr[now].sum[1][i]%mod)%mod;
		}
	}
}
void cut(int now,int l,int r,int x){//偏移-1的懒标记
	if(a0==0){
		de(i,2,1){
			tr[now].sum[x][i+1]=tr[now].sum[x][i];
		}
		tr[now].sum[x][1]=(tr[now].sum[x][2]-b0*(r-l+1)%mod+mod)%mod;
		if(x==1){
			de(i,2,1){
				fo(j,1,3){
					tr[now].data[i+1][j]=tr[now].data[i][j];
				}
			}
			fo(i,1,3){
				tr[now].data[1][i]=(tr[now].data[2][i]-b0*tr[now].sum[2][i]%mod+mod)%mod;
			}
		}else{
			fo(i,1,3){
				de(j,2,1){
					tr[now].data[i][j+1]=tr[now].data[i][j];
				}
			}
			fo(i,1,3){
				tr[now].data[i][1]=(tr[now].data[i][2]-b0*tr[now].sum[1][i]%mod+mod)%mod;
			}
		}
	}else{
		de(i,2,1){
			tr[now].sum[x][i+1]=tr[now].sum[x][i];
		}
		tr[now].sum[x][1]=((tr[now].sum[x][3]-tr[now].sum[x][2]-b0*(r-l+1)%mod)*inv%mod+mod)%mod;
		if(x==1){
			de(i,2,1){
				fo(j,1,3){
					tr[now].data[i+1][j]=tr[now].data[i][j];
				}
			}
			fo(i,1,3){
				tr[now].data[1][i]=((tr[now].data[3][i]-tr[now].data[2][i]-b0*tr[now].sum[2][i]%mod)*inv%mod+mod)%mod;
			}
		}else{
			fo(i,1,3){
				de(j,2,1){
					tr[now].data[i][j+1]=tr[now].data[i][j];
				}
			}
			fo(i,1,3){
				tr[now].data[i][1]=((tr[now].data[i][3]-tr[now].data[i][2]-b0*tr[now].sum[1][i]%mod)*inv%mod+mod)%mod;
			}
		}
	}
}
void pushdown_(int now,int l,int r,int x,int y){//独立下传懒标记
	if(x>0)fo(i,1,x)add(now,l,r,y);
	if(x<0)de(i,-1,x)cut(now,l,r,y);
}
void pushdown(int now,int l,int r){//整体下传懒标记
	if(l==r)return;
    fo(i,1,2){
    	tr[ls].lz[i]+=tr[now].lz[i];
    	tr[rs].lz[i]+=tr[now].lz[i];
		pushdown_(ls,l,mid,tr[now].lz[i],i);
	    pushdown_(rs,mid+1,r,tr[now].lz[i],i);
	    tr[now].lz[i]=0;
	}
}
void build(int now,int l,int r){//建树
	if(l==r){
		fo(i,1,3){
			tr[now].sum[1][i]=f[l-1][i];
			tr[now].sum[2][i]=f[l+1][i];
		}
		fo(i,1,3){
			fo(j,1,3){
				tr[now].data[i][j]=tr[now].sum[1][i]*tr[now].sum[2][j]%mod;
			}
		}
		return;
	}
	build(ls,l,mid);
	build(rs,mid+1,r);
	pushup(now);
}
void pls(int now,int l,int r,int L,int R,int x){//偏移+1
	if(L<=l&&r<=R){
		tr[now].lz[1]+=x;
		pushdown_(now,l,r,x,1);
		return;
	}
	pushdown(now,l,r);
	if(L<=mid)pls(ls,l,mid,L,R,x);
	if(mid+1<=R)pls(rs,mid+1,r,L,R,x);
	pushup(now);
}
void mns(int now,int l,int r,int L,int R,int x){//偏移-1
	if(L<=l&&r<=R){
		tr[now].lz[2]+=x;
		pushdown_(now,l,r,x,2);
		return;
	}
	pushdown(now,l,r);
	if(L<=mid)mns(ls,l,mid,L,R,x);
	if(mid+1<=R)mns(rs,mid+1,r,L,R,x);
	pushup(now);
}
ll query(int now,int l,int r,int L,int R){//求答案
	if(L<=l&&r<=R){
		return tr[now].data[3][1];
	}
	ll ret=0;
	pushdown(now,l,r);
	if(L<=mid)(ret+=query(ls,l,mid,L,R))%=mod;
	if(mid+1<=R)(ret+=query(rs,mid+1,r,L,R))%=mod;
	return ret;
}
int main(){
	n=read();m=read();a0=read();b0=read();
	init();
	build(1,1,n);
	while(m--){
		string s;cin>>s;
		int x=read(),y=read();
		if(s[0]=='p'){
			int l=x+1,r=y+1;
			if(r>n)r=n;//注意边界！！！
			pls(1,1,n,l,r,1);
			l=x-1,r=y-1;
			if(l<1)l=1;//注意边界！！！
			mns(1,1,n,l,r,1);
		}
		if(s[0]=='m'){
			int l=x+1,r=y+1;
			if(r>n)r=n;//注意边界！！！
			pls(1,1,n,l,r,-1);
			l=x-1,r=y-1;
			if(l<1)l=1;//注意边界！！！
			mns(1,1,n,l,r,-1);
		}
		if(s[0]=='q'){
			if(x+1>y-1)puts("0");//注意边界！！！
			else printf("%lld\n",query(1,1,n,x+1,y-1));
		}
	}
    return 0;
}
```
