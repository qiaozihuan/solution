[题目传送门](https://www.luogu.com.cn/problem/P6325)。

## 思路

先将输入离散化，接下来对离散化后的值域分块，那么对于询问 $(x,y)$，我们只需求当前加进的二元组中 $(c,d)$ 满足 $c\ge x,d\ge y$ 的第二小元组（注意自己本身也是一个合法元组），分块中第 $i$ 块的值为 $b_j\in[L_i,R_i]$ 所对应的最大 $a_j$。

对于每个询问 $(x,y)$，从 $y$ 后面开始寻找，若当前遍历的 $i$ 中存在另一个 $b_j=i\land a_j\ge x$（可以用 set 维护），暴力遍历此块，直到满足条件的二元组个数大于 $1$。

可以使用分块优化上述过程，最终时间复杂度为 $\mathcal{O}(n\log n+n\sqrt n)$，因为使用 set 的次数不超过 $2n$。


```cpp
#include <bits/stdc++.h>
#define ll long long
#define mk make_pair
using namespace std;

const int Maxn=4e5+7,V=2e5;
int Q;
int val[Maxn],bin[Maxn],pos[Maxn];
struct ques{
	int opt,x,y;
}q[Maxn],q1[Maxn];
int cnt;

int A[Maxn],B[Maxn],tot;
int L[Maxn],R[Maxn],bl;
set<pair<int,int> >s[Maxn];

int main(){
	scanf("%d",&Q);
	for(int i=1;i<=Q;i++){
		char opt;
		cin>>opt;
		if(opt=='D'){
			int x,y;
			scanf("%d%d",&x,&y);
			q[i]=(ques){1,x,y};
			A[++tot]=x,B[tot]=y;
		}
		else{
			int x;
			scanf("%d",&x);
			q[i]=(ques){0,x,0};
		}
	}
	sort(A+1,A+tot+1),sort(B+1,B+tot+1);
	int acnt=unique(A+1,A+tot+1)-(A+1),bcnt=unique(B+1,B+tot+1)-(B+1);
	for(int i=1;i<=Q;i++) 
		if(q[i].opt) 
			q[i].x=lower_bound(A+1,A+acnt+1,q[i].x)-A,
			q[i].y=lower_bound(B+1,B+bcnt+1,q[i].y)-B,
			q1[++cnt]=(ques){0,q[i].x,q[i].y};

	bl=sqrt(V);
	for(int i=1;i<=bl;i++){
		L[i]=R[i-1]+1;
		R[i]=i*bl;
	}
	if(R[bl]<V) R[++bl]=V,L[bl]=R[bl-1]+1;

	for(int i=1;i<=bl;i++)
		for(int j=L[i];j<=R[i];j++)
			pos[j]=i;

	cnt=0;
	for(int i=1;i<=Q;i++){
		int opt=q[i].opt,x=q[i].x,y=q[i].y;
		if(opt==1){
			val[pos[y]]=max(val[pos[y]],x);
			bin[y]=max(bin[y],x);
			s[y].insert(mk(x,++cnt));
		}
		else{
			int ql=pos[q1[x].y],tq=0,id=-1;
			for(int i=q1[x].y;i<=R[ql] and tq<2;i++){
				if(bin[i]>=q1[x].x){
					auto it=s[i].lower_bound(mk(q1[x].x,0));
					while(it!=s[i].end() and tq<2){
						tq++;if(tq==2)id=it->second;it++;
					}
				}
			}
			for(int i=ql+1;i<=bl and tq<2;i++){
				if(val[i]>=q1[x].x){
					for(int j=L[i];j<=R[i] and tq<2;j++){
						if(bin[j]>=q1[x].x){
							auto it=s[j].lower_bound(mk(q1[x].x,0));
							while(it!=s[j].end() and tq<2){
								tq++;if(tq==2)id=it->second;it++;
							}
						}
					}
				}
			}
			if(id==-1) puts("NE");
			else printf("%d\n",id);
		}
	}	

	system("pause");
	return 0;
}
```
