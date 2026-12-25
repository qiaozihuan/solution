tag: 倍增，按位处理

## 题目

$n$ 个选手进行了 $m$ 场比赛，现有每场比赛的排名

若某选手在 **任意一场** 比赛中名次高于另一位选手，则称该选手强于另一位选手（

若找到一条选手序列，以 $x$ 开头，$y$ 结尾，长为 $L+1$，每个选手都比**相邻的下一个选手**强，则称 $x$“L-强于”$y$

给出 $q$ 个询问 $x,y$，求最小的 $L$ 使 $x$ “$L$-强于” $y$。如果做不到，输出 $-1$

$2\le n\le 10^5,1\le m\le 5,q\le 10^5,x\ne y$

## 题解

$m$ 非常非常小，肯定是这题的核心

把从一个点出发的“强于”关系类比成染色  
考虑一个点的“强于”路径，先染各比赛中低名次的点。然后通过这个低位点在其他比赛中的更高名次（若有的话），染掉一开始未染的点。然后再找新染的点的高位，再染色……发现倍增可以快速解决这个问题（注：rk1 是高名次，rkn 是低名次）

设计一个状态 `f[p][t][i]` 表示从 $i$ 开始，经过 $2^p$ 次染色，在比赛 $t$ 中的**染色范围**，记录其名次最高的选手编号。

求答案时从高位向低位枚举每一位，尝试经过 $2^b$ 次染色后能染到哪。类似求 LCA，能染到算染过头，染不到就转移 $sum=sum+2^b$，最后返回 $sum+1$。  

答案范围 $[1,n-1]$，理由是答案更大时$Len=ans+1>n$，有重复点中间可以删去

预处理状态数 $O(nm\log n)$，转移复杂度可做到 $O(m)$；求解二分复杂度 $O(\log n)$，单次查询复杂度 $O(m^2)$。总复杂度 $O(nm^2\log n+qm^2\log n)$

![](https://cdn.luogu.com.cn/upload/image_hosting/1zw2ulxw.png)  
附图例：`f[2][t][x]=w`及其转移：`f[1][tt][x]=y`&`suc[t][tt][y]=f[1][t][z]=w`
### 实现细节

1. 转移方程 `f[p][t][i]=with min rk_{forall mid}: f[p-1][t][from f[p-1][mid][i] to contest[mid].end ]`  
2. 后缀预处理出一个 `suc[t][s][i]` 表示比赛 $s$ 从选手 $i$ 开始的所有选手经过上一轮染色（$2^{p-1}$ 次）后在比赛 $t$ 中能覆盖范围的最大名次。  
3. 实现时分清“选手编号”和“比赛名次”，按道理怎么存都行，个人为了便于思考全程用的选手编号  
4. 按位求答案时，第一次转移用`f`，因为固定由 $x$ 开始。之后转移用 `suc`，因为已经覆盖了，从谁开始都行。也有可能是我实现不好所以要区分  
5. 数组存储时允许选手重复选即 $x\rarr x\rarr x\rarr \dots$，这么做是为了单调性：$ans$ 次可覆盖，$ans+k$ 次也可覆盖。但一定会求出正确的 $ans$，因为是按最小 $ans$ 累积的 $sum$，按位处理时实质上是在做类似 `for(b) if(sum+2^b<ans) sum+=2^b;return sum+1；`的操作  

另：看提交记录时空占用都比较劣，应该还有优化空间  

### code
码风抽象
```cpp
/*  哎呀，能输出已经很厉害啦*/
#include<iostream>
#include<cstdio>
#include<cassert>
#include<cstring>
#define Rep(i,a,b) for(int i=(a);i<=(b);++i)

using namespace std;
inline int mn(int a,int b){return a<b?a:b;}
const int mN=100005,mM=6,mLG=17;
int n,m;
int list[mM][mN],rk[mM][mN];
int f[mLG][mM][mN];//f[mLG][mM][mM][mN];
int suc[mM][mM][mN];
int fff[mLG][mM][mM][mN];
int lgt[mN];

void buildf(){
   //build lgt[]
   lgt[0]=-1;
   Rep(i,1,n) lgt[i]=lgt[i>>1]+1;
    //build f[0][][]
    Rep(t,1,m)Rep(i,1,n)
    	f[0][t][i]=i;

    //build f[p][][]
#define fp f[p]
#define fq f[p-1]
	for(int p=1,pw=2;pw<=n;++p,pw<<=1){
		Rep(t,1,m){
			Rep(s,1,m){
                int *Suc=suc[t][s],*List=list[s],*Rk=rk[t];
				for(int k=n;k;--k)
					if(k==n||Rk[ fq[t][List[k]] ]<Rk[ Suc[List[k+1]] ])
						Suc[List[k]]=fq[t][List[k]];
					else
						Suc[List[k]]=Suc[List[k+1]];
            }
		}
        memcpy(fff[p-1],suc,sizeof(suc));
		Rep(t,1,m){
			Rep(i,1,n){
				int &F=fp[t][i],*Rk=rk[t];
				F=fq[t][i];
				Rep(s,1,m){
					if(Rk[ suc[t][s][fq[s][i]] ]<Rk[F])
						F=suc[t][s][fq[s][i]];
				}
			}
		}
	}
    int p=lgt[n],pw=1<<p;
	Rep(t,1,m){
		Rep(s,1,m){
			int *Suc=suc[t][s],*List=list[s],*Rk=rk[t];
			for(int k=n;k;--k)
				if(k==n||Rk[ fp[t][List[k]] ]<Rk[ Suc[List[k+1]] ])
					Suc[List[k]]=fp[t][List[k]];
				else
					Suc[List[k]]=Suc[List[k+1]];
        }
	}
    memcpy(fff[p],suc,sizeof(suc));
#undef fp
#undef fq

}
int BS(int x,int y){
	
    int sum=0;//ans=1~n-1(len=2~n)
    int dt,maxbit=lgt[n];
    int g[2][mM];
    Rep(i,1,m) g[0][i]=x;
    while(~maxbit){
        dt=1<<maxbit;

        int *g0=g[0],*g1=g[1],gnew;
        Rep(i,1,m) g1[i]=g0[i];
        if(sum==0){
            Rep(j,1,m){
                g1[j]=f[maxbit][j][x];
            }
        }else
            Rep(j,1,m){
                int *Rk=rk[j];
                Rep(i,1,m){
    				if(Rk[ gnew=fff[maxbit][j][i][g0[i]] ]<Rk[g1[j]])
                    	g1[j]=gnew;
                }
            }
        bool chk=0;
        Rep(i,1,m)
            chk|=(rk[i][g1[i]]<rk[i][y]);
        
        if(!chk){
        	sum|=dt;
            memcpy(g0,g1,sizeof(int)*(m+1));//not sizeof(g1),g1 is a pointer
		}
        if(sum>=n-1) return -1;//!(sum+1<n)
        maxbit--;
    }
    return sum+1<n?sum+1:-1;
}

int main()
{
    scanf("%d%d",&n,&m);
    Rep(i,1,m){
        int *Ls=list[i],*Rk=rk[i];
        Rep(j,1,n){
            scanf("%d",&Ls[j]);
            Rk[Ls[j]]=j;
        }
    }
    buildf();
    int q,x,y;
    scanf("%d",&q);
    while(q--){
        scanf("%d%d",&x,&y);
        assert(x!=y);
        printf("%d\n",BS(x,y));
    }
    return 0;
}
```

#### 碎碎念
初见是一周前和队友见面随了几道区域赛的题，当场理解错题意口嗨了一个 not even wrong 的或最短路。过了几天重看重做，一开始是要感叹一道比赛题目做的比比赛时长还要久的，然后发现又假又改又假又改……主要就是上面“实现细节”部分的东西，到处都在假~~程序设计能力惊人~~，断断续续改了一周多

~~这下不用考虑比赛时长了~~
