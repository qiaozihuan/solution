由于神奇的转移式子喜提最长解。

设 $f_{id,i,s,ax}$ 表示打完第 $id$ 轮，总分数是 $i$，需要补奖励分的状态是 $s$，下一个必须得 $ax$ 分。

- 总分数不包括这一轮的奖励分。
- $s$ 有如下四种状态。
  - $s=0$ 时不需要补奖励分。
  - $s=1$ 时需要补下一次的分数。
  - $s=2$ 时需要补下两次的分数。
  - $s=3$ 时需要补下一次的分数加下两次的分数。
- $ax$ 在没有要求的时候等于 $11$。

转移的时候用当前状态 $f_{id,i,s,ax}$ 更新其他状态。
## 普通轮
考虑对三种情况进行分类讨论。  

对于有变量的直接枚举，然后计算要补的奖励分和增加的总分，判合法后更新。

全中的情况比较特殊，注意当 $s\geq 2$ 时说明上一个也是全中，奖励分没有补全，此时对下一次的得分有要求。

## 最终轮
最终轮不会增加新的奖励分，比较好做。

按照给定的 $7$ 种形式分类讨论就可以了，记得判合法。

## 细节
判断合法有两个基本条件。

1. 设补上了 $w$ 的奖励分且补全了，那么第 $id$ 轮的得分会固定为 $i+w$，要与给定分数比较。

2. 如果 $s=3$ 且这个状态有要求，那么第一次的分数要等于 $ax$。

具体的更新过程即枚举所有变量，对于可能的情况都做一遍，可以见代码。

```cpp
#include<bits/stdc++.h>
#define CKE if(CHECK)
#define FRE if(FIL)
#define int long long
#define MX 505
using namespace std;
const int CHECK=0,FIL=0;
int T,n,a[MX],f[15][MX][4][12];string str,p[MX];
bool dgt(char c){return (c>='0' && c<='9');}
int check(int id,int i,int op=0){
	if(op==0) return (a[id]<0 || a[id]==i);
	else{
		if(a[id]<0) return -1;
		if(i<=a[id] && i+10>=a[id]) return 1;
		return 0;
	}
}
/*
0 没有需奖励的 
1 第一球需奖励1次 
2 前两球需奖励1次 
3 第一球需奖励2次+第二球需奖励1次
   0~10 下一个要求为 x
   11 下一个没啥要求 
   
分讨中add代表这轮加的分数，bns代表这轮补上的奖励分。
check()表示判断补上奖励分后分数是否和题目给定的一样。
solveA()~solveC()是普通轮，由solve1()调用。 
solveI()~solveVII()是最终轮，由solve2()调用。 
实际实现时是用f[id-1][i][s][ax]更新f[i][][][]的。 
*/
void solveA(int id,string w,int i,int s,int lst,int xa){//全中 
	int add=0,bns=0;w="x-";
	add=10;
	if(s>=1) bns+=10;
	if(s<=1){
		if(!check(id-1,i+bns)){return;}
		f[id][i+add+bns][2][11]+=lst;
	}
	if(s==2 || (s==3 && xa>=10)){ 
		if(s>=3) bns+=10;
		//要计算下一球需要的分数
		int ck=check(id-1,i+bns,1);
		if(ck<0) f[id][i+add+bns][3][11]+=lst; 
		if(ck>0) f[id][i+add+bns][3][a[id-1]-(i+bns)]+=lst;
	}
}
void solveB(int id,string w,int i,int s,int lst,int xa){//补中 
	int add=0,bns=0;
	add=10;
	if(s==0){
		if(!check(id-1,i)) return;
		f[id][i+add][1][11]+=lst*(dgt(w[0])?1:10);
	}else if(s==2){
		bns=10;
		if(!check(id-1,i+bns)) return;
		f[id][i+add+bns][1][11]+=lst*(dgt(w[0])?1:10);
	}else{
		int AL=0,AH=9;
		if(dgt(w[0])) AL=AH=w[0]-'0';
		for(int A=AL;A<=AH;A++){
			bns=A;
			if(s==1){
				if(!check(id-1,i+bns)) continue;
				f[id][i+add+bns][1][11]+=lst;
			}else if(xa==11 || xa==A){
				bns+=10;
				if(!check(id-1,i+bns)) continue;
				f[id][i+add+bns][1][11]+=lst;
			}
		}
	}
}
void solveC(int id,string w,int i,int s,int lst,int xa){//没中 
	int add=0,bns=0;
	int AL=0,AH=9;if(dgt(w[0])){AL=AH=w[0]-'0';}
	int BL=0,BH=9;if(dgt(w[1])){BL=BH=w[1]-'0';}
	for(int A=AL;A<=AH;A++) for(int B=BL;B<=BH;B++){
		if(A+B>9) break;
		add=A+B;bns=0;
		if(s>=1) bns+=A;
		if(s>=2) bns+=B;
		if(s>=3) bns+=A;
		if(s==3 && xa!=A && xa!=11) continue; 
		if(!check(id-1,i+bns)) continue;
		f[id][i+add+bns][0][11]+=lst;
	}
}
void Solve1(int id,string w){
	for(int i=0;i<=MX-5;i++){
		for(int s=0;s<=3;s++){
			int LL=(s<3)?11:0;int RR=11;
			for(int xa=LL;xa<=RR;xa++){
				int lst=f[id-1][i][s][xa];
				if(!lst) continue;
				if(!dgt(w[0]) && !dgt(w[1]) && w[1]!='/'){//可能是全中 
					solveA(id,w,i,s,lst,xa);
				}
				if(w[0]!='x' && !dgt(w[1]) && w[1]!='-'){//可能是补中 
					solveB(id,w,i,s,lst,xa);
				}
				if(w[0]!='x' && w[1]!='/' && w[1]!='-'){//可能是没中 
					solveC(id,w,i,s,lst,xa);
				}
			}
		}
	}
}

void solveI(int id,string w,int i,int s,int lst,int xa){// xxx
	int add=0,bns=0;w="xxx";
	add=30;bns=s*10;
	if(!check(id-1,i+bns)){return;}
	if(s==3 && (xa!=11 && xa!=10)){return;}
	f[id][i+add+bns][0][11]+=lst;
}
void solveII(int id,string w,int i,int s,int lst,int xa){// xxA
	int add=0,bns=0;
	int Lo=0,Hi=9;if(dgt(w[2])){Lo=Hi=w[2]-'0';}
	for(int A=Lo;A<=Hi;A++){
		add=20+A;bns=s*10;
		if(!check(id-1,i+bns)){continue;}
		if(s==3 && (xa!=11 && xa!=10)){continue;}
		f[id][i+add+bns][0][11]+=lst;
	}
}
void solveIII(int id,string w,int i,int s,int lst,int xa){// xA/
	int add=20,bns=0;
	int Lo=0,Hi=9;if(dgt(w[1])){Lo=Hi=w[1]-'0';}
	for(int A=Lo;A<=Hi;A++){
		bns=0;
		if(s>=1) bns+=10;
		if(s>=2) bns+=A;
		if(s>=3) bns+=10;
		if(!check(id-1,i+bns)){continue;}
		if(s==3 && (xa!=11 && xa!=10)){continue;}
		f[id][i+add+bns][0][11]+=lst;
	}
}
void solveIV(int id,string w,int i,int s,int lst,int xa){// xAB
	int add=0,bns=0;
	int AL=0,AH=9;if(dgt(w[1])){AL=AH=w[1]-'0';}
	int BL=0,BH=9;if(dgt(w[2])){BL=BH=w[2]-'0';}
	for(int A=AL;A<=AH;A++) for(int B=BL;B<=BH;B++){
		if(A+B>9) continue;
		add=10+A+B;
		bns=0;
		if(s>=1) bns+=10;
		if(s>=2) bns+=A;
		if(s>=3) bns+=10;
		if(!check(id-1,i+bns)){continue;}
		if(s==3 && (xa!=11 && xa!=10)){continue;}
		f[id][i+add+bns][0][11]+=lst;
	}
}
void solveV(int id,string w,int i,int s,int lst,int xa){// A/x
	int add=20,bns=0;
	int AL=0,AH=9;if(dgt(w[0])){AL=AH=w[0]-'0';}
	for(int A=AL;A<=AH;A++){
		bns=0;
		if(s==1) bns=A;
		if(s==2) bns=10;
		if(s==3) bns=10+A;
		if(!check(id-1,i+bns)){continue;}
		if(s==3 && (xa!=11 && xa!=A)){continue;}
		f[id][i+add+bns][0][11]+=lst;
	}
}
void solveVI(int id,string w,int i,int s,int lst,int xa){// A/B
	int add=0,bns=0;
	int AL=0,AH=9;if(dgt(w[0])){AL=AH=w[0]-'0';}
	int BL=0,BH=9;if(dgt(w[2])){BL=BH=w[2]-'0';}
	for(int A=AL;A<=AH;A++) for(int B=BL;B<=BH;B++){
		add=10+B;
		bns=0;
		if(s==1) bns=A;
		if(s==2) bns=10;
		if(s==3) bns=10+A;
		if(!check(id-1,i+bns)){continue;}
		if(s==3 && (xa!=11 && xa!=A)){continue;}
		f[id][i+add+bns][0][11]+=lst;
	}
}
void solveVII(int id,string w,int i,int s,int lst,int xa){// AB-
	int add=0,bns=0;
	int AL=0,AH=9;if(dgt(w[0])){AL=AH=w[0]-'0';}
	int BL=0,BH=9;if(dgt(w[1])){BL=BH=w[1]-'0';}
	for(int A=AL;A<=AH;A++) for(int B=BL;B<=BH;B++){
		if(A+B>9) continue;
		add=A+B;
		bns=0;
		if(s==1) bns=A;
		if(s==2) bns=A+B;
		if(s==3) bns=A+A+B;
		if(!check(id-1,i+bns)){continue;}
		if(s==3 && (xa!=11 && xa!=A)){continue;}
		f[id][i+add+bns][0][11]+=lst;
	}
}
void Solve2(int id,string w){
	for(int i=0;i<=MX-5;i++){
		for(int s=0;s<=3;s++){
			int LL=(s<3)?11:0;int RR=11;
			for(int xa=LL;xa<=RR;xa++){
				int lst=f[id-1][i][s][xa];
				if(!lst) continue;
		if(!dgt(w[0]) && (w[1]=='x' || w[1]=='?') && (w[2]=='x' || w[2]=='?')){// xxx
			solveI(id,w,i,s,lst,xa);
		}
		if(!dgt(w[0]) && (w[1]=='x' || w[1]=='?') && (dgt(w[2]) || w[2]=='?')){// xxA
			solveII(id,w,i,s,lst,xa);
		}
		if(!dgt(w[0]) && (dgt(w[1]) || w[1]=='?') && (w[2]=='/' || w[2]=='?')){// xA/
			solveIII(id,w,i,s,lst,xa);
		}
		if(!dgt(w[0]) && (dgt(w[1]) || w[1]=='?') && (dgt(w[2]) || w[2]=='?')){// xAB
			solveIV(id,w,i,s,lst,xa);
		}
		if(w[0]!='x' && (w[1]=='/' || w[1]=='?') && (w[2]=='x' || w[2]=='?')){// A/x
			solveV(id,w,i,s,lst,xa);
		}
		if(w[0]!='x' && (w[1]=='/' || w[1]=='?') && (dgt(w[2]) || w[2]=='?')){// A/B
			solveVI(id,w,i,s,lst,xa);
		}
		if(w[0]!='x' && (dgt(w[1]) || w[1]=='?') && (w[2]=='-' || w[2]=='?')){// AB-
			solveVII(id,w,i,s,lst,xa);
		}
			}
		}
	}
}

signed main(){
	FRE freopen("bow.in","r",stdin);
	FRE freopen("bow.out","w",stdout);
	cin>>T;while(T--){
		//初始化 
		cin>>n>>str;
		for(int i=1;i<=n;i++) cin>>a[i];
		for(int i=0;i<=n;i++) for(int j=0;j<=MX-5;j++){
			f[i][j][0][11]=f[i][j][1][11]=f[i][j][2][11]=0;
			for(int ww=0;ww<=11;ww++) f[i][j][3][ww]=0;
		}
		f[0][0][0][11]=1;
		//预处理每一轮对应的条件 
		for(int i=1;i<=n;i++){
			p[i]="";for(int j=i*2-2;j<i*2;j++) p[i]+=str[j];}
		p[n]+=str[n*2];
		//分别处理普通轮和最终轮 
		for(int i=1;i<n;i++){Solve1(i,p[i]);}
		Solve2(n,p[n]);
		//统计答案 
		int res=0;
		if(a[n]<0){for(int j=0;j<=MX-5;j++) res+=f[n][j][0][11];}
		else{res=f[n][a[n]][0][11];}
		cout<<res<<'\n';
	}
	return 0;
}
```
