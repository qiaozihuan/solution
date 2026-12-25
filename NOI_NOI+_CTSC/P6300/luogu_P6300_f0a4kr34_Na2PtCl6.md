设长度为 $i$ 的木棍的个数为 $cnt_i$，用原材料最多能拼成 $f_l$ 根长度为 $l$ 的木棍。
 
容易发现，只要求出每个大于零的 $f_l$，题目就解决了。

## 三个式子，三种暴力
### 一.
对于每个 $l$ 枚举可以组成它的 $i$ 和 $j$。

 $$f_l= \left\lfloor \frac{1}{2} \sum_{i,j \in[1,m],i+j=l} \min \{ cnt_i, cnt_j \} \right\rfloor$$
 
 总的时间复杂度 $O(m^2)$。
 ### 二.
 每次从原材料里选两种长度的木棍（也有可能等长）。
 $$f_l=\left\lfloor \frac{1}{2} \sum_{i,j\in a_k,  i+j=l}\min\{cnt_i,cnt_j\}\right\rfloor$$
 总的时间复杂度 $O(n^2)$。
 ### 三.
 把第一个式子写成卷积的形式。
 $$f_l=\left\lfloor \frac{1}{2} \sum_{i+j=l} \sum_{k=1}^n  [cnt_i\geq k][cnt_j\geq k] \right      \rfloor$$
 $$\quad=\left\lfloor \frac{1}{2}  \sum_{k=1}^n \sum_{i+j=l} [cnt_i\geq k][cnt_j\geq k]        \right\rfloor$$
 
 总的时间复杂度 $O(nm\operatorname{log}m)$。
 
 ## 优化
因为对于一个给定的 $t$，大于 $t$ 的 $cnt_i$
  的 $i$ 的个数只有 $O(\min\{\dfrac nt,m\})$ 个，所以就上根号分治那套，即小于等于 $t$ 的部分使用暴力三，而大于 $t$ 的部分使用暴力二。
  
一个要注意的点是两部分的计算有重复，在跑暴力二的时候别忘了减去之前多算的贡献。
  
 总的时间复杂度是 $O(tm\operatorname{log}m+(\dfrac{n}{t})^2)$，$t=\sqrt[3]{\dfrac{2n^2}{m\operatorname{log}m}}$ 时理论上最优。最终复杂度是 $O((nm\operatorname{log}m)^\frac2 3)$ 级别的，可过。
 ## 代码
 ```cpp
 #include<bits/stdc++.h>
using namespace std;
const int maxn=400004;
const double pi=acos(-1);
int n,m,l,tmp,lim=1,maxd,tot,res1,res2;
int a[maxn],cnt[maxn],r[maxn],g1[maxn],g2[maxn],id[maxn];

struct C{
	double a,b;
	C operator + (C &y)const{
		return (C){a+y.a,b+y.b};
	}
	C operator - (C &y)const{
		return (C){a-y.a,b-y.b};
	}
	C operator * (C &y)const{
		return (C){a*y.a-b*y.b,b*y.a+a*y.b};
	}
}zv,f[maxn];

void read(int &x){
	char c=getchar();x=0;
	for(;c<'0'||c>'9';c=getchar());
	for(;c>='0'&&c<='9';c=getchar())
		x=x*10+c-48;
}

int _min(const int &a,const int &b){ return a<b?a:b;}

void FFT(C *s,int op){
	for(int i=0;i<lim;i++)
		if(i<r[i])
			swap(s[i],s[r[i]]);
	for(int dep=1;dep<=maxd;dep++){
		int M=1<<dep;
		C wn=(C){cos(2.0*pi/M),op*sin(2.0*pi/M)};
		for(int i=0;i<lim;i+=M){
			C w=(C){1.0,0.0};
			for(int j=0;j<M/2;j++){
				C u=w*s[i+j+M/2],v=s[i+j];
				s[i+j]=v+u;
				s[i+j+M/2]=v-u;
				w=w*wn;
			}
		}
	}
	if(op==-1)
		for(int i=0;i<lim;i++)
			s[i].a=s[i].a/lim+0.5;
}

signed main(){
	read(n),read(m);
	int T=cbrt(n*n*1.0/(m*log2(m)));
	for(int i=1;i<=n;i++){
		read(a[i]);
		cnt[a[i]]++;
	}
	while(lim<=m*2){
		maxd++;
		lim<<=1;
	}
	for(int i=0;i<lim;i++)
		r[i]=(r[i>>1]>>1)|((i&1)<<(maxd-1));
	for(int i=1;i<=T;i++){
		for(int j=1;j<=m;j++)
			f[j].a=(cnt[j]>=i)?1:0;
		FFT(f,1);
		for(int j=0;j<lim;j++)
			f[j]=f[j]*f[j];
		FFT(f,-1);
		for(int j=0;j<lim;j++)
			g1[j]+=f[j].a;
		for(int j=0;j<lim;j++)
			f[j]=zv;
	}
	for(int i=1;i<=m;i++)
		if(cnt[i]>T)
			id[++tot]=i;
	for(int i=1;i<=tot;i++)
		for(int j=1;j<=tot;j++){
			g2[id[i]+id[j]]+=_min(cnt[id[i]],cnt[id[j]]);
			g1[id[i]+id[j]]-=T;
		}
	for(int i=1;i<lim;i++){
		int g=(g1[i]+g2[i])/2;
		if(g>res1){
			res1=g;
			res2=i;
		}
	}	
	printf("%d %d\n",res1,res2);
	return 0;
}
 ```
