这个是不是难度在于实现？

## 题意
给出一个仅有 $0\sim9,+,(,),?$ 的字符串，求将每个 $?$ 替换为前面的字符后为合法表达式的字符串的值的和。

## 思路
首先这个括号的意义其实不是很大，相当于带点限制条件的空格，限制条件为以下四个：

- 不能存在 `(+`，`+)`,`()`，`)(`；
- `)` 不能放开头，`(` 不能放结尾；
- 每个前缀中 `(` 的个数必须要大于等于 `)` 的个数；
- 整个字符串中 `(`，`)` 的数量相等。

前面两个转移是很好处理的，后面两个的解决办法也比较经典，就是将左括号和有括号的个数的差（注意不是绝对值）记入一维状态，然后保证这一维在转移的时候 $\ge 0$，并且在最后 $=0$。

这时很容易设出状态 $f_{i,j,0/1/2/3}$ 表示枚举到第 $i$ 位，左括号和有括号的个数的差为 $j$，当前位为 `+` 或 `(` 或 `)` 或数字的方案值总和。很显然转移的时候需要维护方案数，所以还要设一个差不多的数组 $g_{i,k,0/1/2/3}$。

这时会发现一个问题，因为在两位及以上的数字中 $0$ 不能作为开头，但是单独一个 $0$ 又可以存在并造成贡献，于是我们再维护一个数组 $h_{i,j,k,0/1/2/3}$ 表示当前维护的极长后缀数字串当前的值，这样在处理 $0$ 的时候会比较方便（不然就得将第三维多设一个 $4$ 表示当前位为零，个人感觉分类讨论会更多）。

::::success[code]
```
//by Milim uid:964876
#include<bits/stdc++.h>
#define int long long
#define mod 998244353ll
namespace Rimuru{
	const int N=3005;
	int n;
	string s;
	int f[N][4],g[N][4],h[N][4];
	int nf[N][4],ng[N][4],nh[N][4];
	void Main(){
		cin>>s;
		n=s.size();
		g[0][0]=1;
		for(int i=1;i<=n;i++){
			char ch=s[i-1];
			memset(nf,0,sizeof(nf));
			memset(ng,0,sizeof(ng));
			memset(nh,0,sizeof(nh));
			for(int j=0;j<=i-1;j++){
				for(int k=0;k<4;k++){
					int cnt=g[j][k];
					int sumf=f[j][k];
					int sumc=h[j][k];
					if(cnt==0&&sumf==0&&sumc==0)continue;
					auto add=[&](int nj,int nk,int ncnt,int nsumf,int nsumc){
						ng[nj][nk]=(ng[nj][nk]+ncnt)%mod;
						nf[nj][nk]=(nf[nj][nk]+nsumf)%mod;
						nh[nj][nk]=(nh[nj][nk]+nsumc)%mod;
					};
					if(k==1||k==2){
						int Sumf=(sumf+sumc)%mod;
						if(ch=='+')add(j,0,cnt,Sumf,0);
						else if(ch==')'){if(j>0)add(j-1,3,cnt,Sumf,0);}
                        else if(ch=='?'){
							add(j,0,cnt,Sumf,0);
							if(j>0)add(j-1,3,cnt,Sumf,0);
						}
					}
					if(k==1){
						if(isdigit(ch)){
							int d=ch-'0';
							int nsumc=(sumc*10+d*cnt)%mod;
							add(j,1,cnt,sumf,nsumc);
						}else if(ch=='?'){
							int ncnt=cnt*10%mod;
							int nsumf=sumf*10%mod;
							int nsumc=(sumc*100+45*cnt)%mod;
							add(j,1,ncnt,nsumf,nsumc);
						}
					}else if(k==0){
						if(isdigit(ch)){
							int d=ch-'0';
							if(d==0)add(j,2,cnt,sumf,0);
							else add(j,1,cnt,sumf,d*cnt%mod);
						}else if(ch=='(')add(j+1,0,cnt,sumf,0);
						else if(ch=='?'){
							add(j,2,cnt,sumf,0);
							add(j,1,9*cnt%mod,9*sumf%mod,45*cnt%mod);
							add(j+1,0,cnt,sumf,0);
						}
					}else if(k==3){
						if(ch=='+')add(j,0,cnt,sumf,0);
						else if(ch==')'){if(j>0)add(j-1,3,cnt,sumf,0);}
                        else if(ch=='?'){
							add(j,0,cnt,sumf,0);
							if(j>0)add(j-1,3,cnt,sumf,0);
						}
					}
				}
			}
			for(int j=0;j<=i;j++){
				for(int k=0;k<4;k++){
					f[j][k]=nf[j][k];
					g[j][k]=ng[j][k];
					h[j][k]=nh[j][k];
				}
			}
		}
		int ans=0;
		ans=(ans+f[0][3])%mod;
		ans=(ans+f[0][1]+h[0][1])%mod;
		ans=(ans+f[0][2])%mod;
		write(ans);
#if DEBUG
		debug();
#endif
	}
}
```
::::
