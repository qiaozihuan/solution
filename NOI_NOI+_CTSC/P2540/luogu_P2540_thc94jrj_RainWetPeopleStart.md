原来的 DP 出散牌的题解被撤了，这里补一篇。

首先，考虑朴素的 dfs，暴力搜每次出什么牌。

考虑优化，只搜顺子，三带和四带，其他的用牌的种类数算即可，这个做法加点剪枝即可拿到 80 分以上。

瓶颈在搜上面，顺子很难快速处理，考虑快速处理三带和四带。

考虑 dp，记 $f_{a,b,c,d,e}$ 表示出完 $a$ 张单牌，$b$ 个对子，$c$ 个三带，$d$ 个炸弹，$e$ 张王的最小次数（这里王不算单牌）。

初始 $f_{0,0,0,0,0}=0$，其余 $f$ 取正无穷。 

下面是转移。(因 case 太多，不保证没有错误，若有请指出)

如果下标不合法就不做该情况的转移。

下文用 $a\leftarrow b$ 表示将 $a$ 变成 $\min(a,b)$。

- case1 出单牌

$f_{a,b,c,d,e}\leftarrow f_{a-1,b,c,d,e}+1$。

- case2 出对子

$f_{a,b,c,d,e}\leftarrow f_{a,b-1,c,d,e}+1$。

- case3 出三张

$f_{a,b,c,d,e}\leftarrow f_{a,b,c-1,d,e}+1$。

- case4 出炸弹

$f_{a,b,c,d,e}\leftarrow f_{a,b,c,d-1,e}+1$。

- case5 出一张王

$f_{a,b,c,d,e}\leftarrow f_{a,b,c,d,e-1}+1$。

- case6 出火箭

$f_{a,b,c,d,e}\leftarrow f_{a,b,c,d,e-2}+1$。

- case7 出三带一（带单牌）

$f_{a,b,c,d,e}\leftarrow f_{a-1,b,c-1,d,e}+1$。

- case8 出三带一（带王）

$f_{a,b,c,d,e}\leftarrow f_{a,b,c-1,d,e-1}+1$。

- case9 出三带二

$f_{a,b,c,d,e}\leftarrow f_{a,b-1,c-1,d,e}+1$。

- case10 出四带二（带两个不一样的单牌）

$f_{a,b,c,d,e}\leftarrow f_{a-2,b,c,d-1,e}+1$。

- case11 出四带二（带两个一样的单牌）

$f_{a,b,c,d,e}\leftarrow f_{a,b-1,c,d-1,e}+1$。

- case12 出四带二（带一单一王）

$f_{a,b,c,d,e}\leftarrow f_{a-1,b,c,d-1,e-1}+1$。

- case13 出四带二（带两王）

$f_{a,b,c,d,e}\leftarrow f_{a,b,c,d-1,e-2}+1$。

- case14 出四带二（带两个不一样的对子）

$f_{a,b,c,d,e}\leftarrow f_{a,b-2,c,d-1,e}+1$。

- case15 出四带二（带两个一样的对子）

$f_{a,b,c,d,e}\leftarrow f_{a,b,c,d-2,e}+1$。

- case16 拆三带

$f_{a,b,c,d,e}\leftarrow f_{a+1,b+1,c-1,d,e}$。

- case17 拆四带

$f_{a,b,c,d,e}\leftarrow f_{a+1,b,c+1,d-1,e}$。

说明：

本题中，拆对子一定不优，把三带/炸弹全部拆成单张也不优，把炸弹拆成两个对子的情况可以调整到能被转移到的情况，故上文转移是对的。

附代码（可读性不是特别高）：


```cpp
#include<bits/stdc++.h>
#define Rf(i,a,b) for(int i=(a);i<=(b);i++)
#define Rb(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
#define jp8 push_back
using namespace std;
const int N=20;
int cnt[N];
//3 4 5 6 7 8 9 10J Q K A 2 Joker
//1 2 3 4 5 6 7 8 9 1011121314
int to[]={14,12,13,1,2,3,4,5,6,7,8,9,10,11};int n;
int ans=0;
int f[28][20][15][12][5];
inline void dfs(int now){
	if(now>=ans) return;//cout<<now<<endl;
	int len=0;int pf[]={0,5,3,2};
	Rf(p,1,3){
		len=0;
		Rf(i,1,12){
			if(cnt[i]<p) len=0;
			else len++;
			if(len>=pf[p]){
				Rf(q,pf[p],len){
					Rf(j,0,q-1) cnt[i-j]-=p;
					dfs(now+1);
					Rf(j,0,q-1) cnt[i-j]+=p;
				}
			}
		}
	}
	int oc=0,dc=0,tc=0,bm=0;
	Rf(i,1,13){
		if(cnt[i]==1) oc++;
		if(cnt[i]==2) dc++;
		if(cnt[i]==3) tc++;
		if(cnt[i]==4) bm++;
	}now+=f[oc][dc][tc][bm][cnt[14]];
	ans=min(ans,now);
}
void slv(){
	memset(cnt,0,sizeof(cnt));
	Rf(i,1,n){
		int a,b;cin>>a>>b;
		cnt[to[a]]++;
	}ans=100;
	dfs(0);cout<<ans<<endl;
}int zhengpai(int a,int b,int c,int d,int e){
	return min(
	(a>0)?f[a-1][b][c][d][e]:100,
	min(min((b>0)?f[a][b-1][c][d][e]:100,
	(c>0)?f[a][b][c-1][d][e]:100),
	min((d>0)?f[a][b][c][d-1][e]:100,
	(e>0)?f[a][b][c][d][e-1]:100)))+1;
}int sandai(int a,int b,int c,int d,int e){
	return min(
	(c>0&&a>0)?f[a-1][b][c-1][d][e]:100,
	min((c>0&&e>0)?f[a][b][c-1][d][e-1]:100,
	(c>0&&b>0)?f[a][b-1][c-1][d][e]:100))+1;
}int others(int a,int b,int c,int d,int e){
	return min(
	(e>1)?f[a][b][c][d][e-2]+1:100,
	min((c>0)?f[a+1][b+1][c-1][d][e]:100,
	(d>0)?f[a+1][b][c+1][d-1][e]:100));
}int sidai(int a,int b,int c,int d,int e){
	return min(
	min((d>0&&a>1)?f[a-2][b][c][d-1][e]:100, 
	(d>0&&a>0&&e>0)?f[a-1][b][c][d-1][e-1]:100
	),min(min((d>0&&b>0)?f[a][b-1][c][d-1][e]:100,
	(d>0&&e>1)?f[a][b][c][d-1][e-2]:100
	),min((d>1)?f[a][b][c][d-2][e]:100,
	(d>0&&b>1)?f[a][b-2][c][d-1][e]:100)))+1; 
}int modify(int a,int b,int c,int d,int e){
	return min(min(zhengpai(a,b,c,d,e),sandai(a,b,c,d,e)),min(sidai(a,b,c,d,e),others(a,b,c,d,e)));
}void init(){
	f[0][0][0][0][0]=0;
	Rf(d,0,8){
		Rf(c,0,12){
			Rf(a,0,25){
				Rf(b,0,15){
					Rf(e,0,2){
						if(a==0&&b==0&&c==0&&d==0&&e==0) continue;
						f[a][b][c][d][e]=modify(a,b,c,d,e);
						//if(a+b+c+d+e<=10)cout<<a<<' '<<b<<' '<<c<<' '<<d<<' '<<e<<' '<<f[a][b][c][d][e]<<endl;
					}
				}
			}
		}
	}//cout<<sidai(0,3,0,1,0);
	//cout<<f[0][2][0][0][0];
}
int main(){init();
	int t;cin>>t>>n;while(t--) slv();
    return 0;
}
```
