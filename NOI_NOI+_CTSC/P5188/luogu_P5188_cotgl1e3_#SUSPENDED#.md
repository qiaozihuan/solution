首先容易发现对于两个矩阵相乘时唯一会炸的地方就在于中间的交交界点是可以破开走两步的，举个例子：以 $f_x$ 表示走 $x$ 步时的矩阵，假如要走 $a+b$ 步，由走 $a$ 步的情况与走 $b$ 步的情况相乘合并而来也就是 $f_{a+b}=f_a \times f_b$，那么直接相乘就无法统计在 $a$ 与 $a+1$ 这两步去逛超市的情况，影响是非常大的。那么最直观的考虑就是再加上 $f_{a-1} \times f_2 \times f_{b-1}$，但是这样就会统计两次在 $(a-1,a),(a,a+1),(a+1,a+2)$ 都不逛超市的的情况，那么容易发现这种情况的次数就是 $f_{a-1} \times f_1^2 \times f_{b-1}$的答案，那么再减去这个值即可。之后就只用想去处理 $f_{a+b-1}$ 的值，首先想到 $f_{a+b-1}=f_a \times f_{b-1}$，但是还是一样没法处理 $a$ 与 $a+1$ 这两步去逛超市的情况，那么容易想到再加上 $f_{a-1} \times f_b$，也就是不考虑在 $a-1$ 与 $a$ 这两步去逛超市的情况，与 $f_{a+b}$ 类似的想法就是在减去同时不在 $(a-1,a),(a,a+1)$ 不去逛超市的情况，非常巧的发现就是 $f_{a-1} \times f_1 \times f_{b-1}$，那么减去即可。这样的做法就是以容斥的思想去处理合并时的边界情况，我觉的挺巧妙的，但是常数非常非常非常非常大，因为要乘好几次。

之后加个容斥就没了，容斥就不多说了。

上代码：
```cpp
#include<bits/stdc++.h>
#define LL long long
#define rint register int
using namespace std;bool o1;
int n,m,a1,b1,t,p,P=5557,ANS,A[1000],B[1000],C[1000],o;
char c1[6];
struct node{
	int a[30][30];
	node(){memset(a,0,sizeof(a));}
	node operator * (const node &_) const{//矩阵乘法
		node rst;
		for(rint i=1;i<=n;i++)
			for(rint j=1;j<=n;j++)
				for(rint k=1;k<=n;k++)
					(rst.a[j][k]+=a[j][i]*_.a[i][k])%=P;
		return rst;
	}
	node operator + (const node &_) const{
	//两个矩阵相加,其实就是将每一个点的两个值相加，减法同理
		node rst;
		for(rint i=1;i<=n;i++)
			for(rint j=1;j<=n;j++)
				rst.a[i][j]=(a[i][j]+_.a[i][j])%P;
		return rst;
	}
	node operator - (const node &_) const{//矩阵减法
		node rst;
		for(rint i=1;i<=n;i++)
			for(rint j=1;j<=n;j++)
				rst.a[i][j]=(a[i][j]-_.a[i][j]+P)%P;
		return rst;
	}
}nw[35],Nw[35],ans,Ans,tmp,Tmp;
bool o2;int main(){
	scanf("%d%d",&n,&m);
	for(rint i=1;i<=m;i++){
		scanf("%d%d%s",&a1,&b1,c1);
		t=0;
		for(rint j=0;j<strlen(c1);j++){
			if(c1[j]=='B')t|=1;
			if(c1[j]=='J')t|=2;
			if(c1[j]=='M')t|=4;
			if(c1[j]=='P')t|=8;
		}
		A[i]=a1,B[i]=b1,C[i]=t;
	}
	cin>>p;
	if(p==1){cout<<0;return 0;}
	n++;
	for(int T=0;T<16;T++){//容斥
		memset(nw[0].a,0,sizeof(nw[0].a));
		memset(nw[1].a,0,sizeof(nw[1].a));
		for(int i=1;i<=m;i++){
			nw[0].a[A[i]][B[i]]++;//加边
			if((C[i]|T)==T)nw[1].a[A[i]][B[i]]++;
		}
		nw[0].a[1][n]=1,nw[0].a[n][n]=1;
		for(rint i=1;i<=n;i++)
			for(rint j=1;j<=n;j++)
				for(rint k=1;k<=n;k++)
					(nw[1].a[j][k]+=nw[0].a[j][i]*nw[0].a[i][k])%=P;
		Nw[1]=nw[0];
		//对于步数1,2的情况要预处理一遍
		for(rint i=2;i<=30;i++){
			Nw[i]=
			Nw[i-1]*nw[i-1]+
			nw[i-1]*Nw[i-1]-
			Nw[i-1]*nw[0]*Nw[i-1];
			//Nw[i]表示走(1<<i)-1步的情况
			nw[i]=
			nw[i-1]*nw[i-1]+
			Nw[i-1]*nw[1]*Nw[i-1]
			-Nw[i-1]*nw[0]*nw[0]*Nw[i-1];
			//nw[i]表示走(1<<i)步的情况
		}
		o=p-1,ans=nw[1],Ans=nw[0];
		//开头是走两步的情况，假如目前走了x步ans代表x步的情况，Ans表示走x-1步
		if(o&1){
			Ans=nw[1];//走两步
			ans=Nw[2];//走三步
			o--;
		}
		//因为合并时不能合并长度为1的步数，会比较麻烦，于是这边有一个预处理
		for(rint i=1;i<=30;i++)if(o&(1<<i)){
			Tmp=Ans;
			Ans=
			Tmp*nw[i]+
			ans*Nw[i]-
			Tmp*nw[0]*Nw[i];
			ans=
			ans*nw[i]+
			Tmp*nw[1]*Nw[i]-
			Tmp*nw[0]*nw[0]*Nw[i];
			//这边的合并的过程与前面是一样的
		}
		if(T==0||T==3||T==5||T==6||T==9||T==10||T==12||T==15)ANS=(ANS+ans.a[1][n])%P;
		else ANS=(ANS-ans.a[1][n]+P)%P;
		//容斥计算结果
	}
	cout<<ANS;
	return 0;
}
```
