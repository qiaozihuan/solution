# [P11398](https://www.luogu.com.cn/problem/P11398)       

怎么没有人写 $O(k\log)$ 的做法。      

考虑定期重构。发现修改是增加 $a$，所以对于一个前缀，它的众数要么不变，要么变成曾经被修改过位置的 $b$。           

令阈值为 $B$，修改的时候将对应位置的 $b$ 放进答案候选，如果答案候选个数超过 $B$ 就从头跑一遍计算众数。询问的时候倒着走，并维护所有数的出现次数。对于答案候选，维护一个线段树，单点修改全局 $\max$，然后比较答案候选的最大众数与原答案即可。复杂度 $O(\frac{nq}{B}+qB+{\sum{k}\log B})$，取 $B=180$ 左右就过了。线段树不建议写递归版的，可能被卡常。          

代码：      


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int n,q,ccccc,a[300003],b[300003],k1,k2,k3,k4,k5,k6,k7,k8,k9;
int idx,num[300003],stk[300003];
ll vvv;
ll cnt[300003],apr[300003];
pair<ll,int>mxv[5003];
int lf[5003],zs[300003];
void build(int now,int l,int r){
	if(l==r){mxv[now]=make_pair(cnt[stk[l]],stk[l]);lf[l]=now;return;}
	build(now*2,l,((l+r)>>1));
	build(now*2+1,((l+r)>>1)+1,r);
	mxv[now]=max(mxv[now*2],mxv[now*2+1]);
	return;
}
void rebuild(){
	pair<ll,int>zz=make_pair(0,0);
	for(int i=1;i<=n;i++)apr[i]=0;
	for(int i=1;i<=n;i++){
		apr[b[i]]+=a[i];
		zz=max(zz,make_pair(apr[b[i]],b[i]));
		zs[i]=zz.second;
	}
	return;
}
int read(){
	int xx=0,ff=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')ff=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		xx=xx*10+ch-'0';
		ch=getchar();
	}
	return xx*ff;
}
ll readl(){
	ll xx=0,ff=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')ff=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		xx=xx*10ll+ch-'0';
		ch=getchar();
	}
	return xx*ff;
}
void write(int X){
	if(X>9)write(X/10);
	putchar('0'+(X%10));
	return;
}
int main(){
	ccccc=read();n=read();q=read();
	for(int i=1;i<=n;i++){a[i]=read();b[i]=read();}
	rebuild();
	for(int i=1;i<=n;i++)cnt[b[i]]+=a[i];
	while(q--){
		k1=read();
		if(k1==1){
			k2=read();k3=read();
			a[k2]+=k3;
			cnt[b[k2]]+=k3;
			if(num[b[k2]]==0){
				num[b[k2]]=++idx;
				stk[idx]=b[k2];
			}
		}
		else{
			vvv=readl();
			if(idx)build(1,1,idx);
			else mxv[1]=make_pair(0,0);
			for(int i=n;i;i--){
				vvv^=1ll*a[i]*max(mxv[1],make_pair(cnt[zs[i]],zs[i])).second;
				if(!vvv){
					for(int j=i+1;j<=n;j++)cnt[b[j]]+=a[j];
					write(n-i+1);
					putchar('\n');
					break;
				}
				cnt[b[i]]-=a[i];
				if(num[b[i]]){
					mxv[lf[num[b[i]]]].first=cnt[b[i]];
					for(int j=lf[num[b[i]]]/2;j;j>>=1)mxv[j]=max(mxv[j<<1],mxv[j<<1|1]);
				}
			}
		}
		if(idx==180){
			rebuild();
			for(int i=1;i<=idx;i++)num[stk[i]]=0;
			idx=0;
		}
	}
	return 0;
}
```
