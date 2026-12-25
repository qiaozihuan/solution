## 前言

赛时在物理课，赛后瞄了一眼，一股生物味：这不就是生物老师讲过的原题嘛！喝喝粥糊了糊就解决了。

由于笔者自身原因，如果你有不懂的名词可以在【名词解释】部分查询，若还有不懂可以在评论区指出~~并臭骂笔者~~。

## 正文

这题最重要的思想就是测交和回交。

首先，如果有隐性性状个体，那就很容易了，将它们全部挑出来，然后用其中的一个和剩下的反复杂交 $p$ 次，出现隐性性状后代的个体就是杂合子，否则就是纯合子。

如果没有，可以考虑分成若干组，每组 $2$ 个个体去创造隐性性状个体，一组中只可能是 $\{\texttt{AA},\texttt{AA}\},\{\texttt{AA},\texttt{Aa}\},\{\texttt{Aa},\texttt{Aa}\}$ 这三种情况。所以，我们可以考虑让每一组的个体先杂交 $q$ 次，再让得到的个体和亲代回交 $r$ 次，如果回交前或回交后得到隐性性状个体了，那么结束这个创造过程，用这个隐性性状个体去测交就可以了。

有个优化：

- 如果你测交前创造隐性性状个体的过程中在一组中失败了，那么这组可以确定为 $\{\texttt{AA},\texttt{AA}\}$；
- 如果你测交前创造隐性性状个体的过程中在回交前得到了这样的个体，那么这组可以确定为 $\{\texttt{Aa},\texttt{Aa}\}$；

这样，可以不必测交浪费杂交次数。

经过[多次提交检验](https://www.luogu.com.cn/record/list?pid=P10384&user=381463)，当 $p=22,q=15,r=1$ 时可以在比较少的次数内通过。

关于正确率，Ri 的文章中已经有清晰证明，不再赘述。

## 名词解释

测交：用 $\texttt{aa}$ 去和 $\texttt{A\_}$ 杂交的过程，其中 $\texttt{\_}$ 表示不知道是 $\texttt{A}$ 还是 $\texttt{a}$。

回交：两个个体使用 `cross` 函数杂交后，将剩下的个体与原先这两个个体中的一个进行杂交的过程。

隐性性状个体：基因型为 $\texttt{aa}$ 的个体。

杂合子：基因型为 $\texttt{Aa}$ 的个体。

纯合子：基因型为 $\texttt{AA}$ 或 $\texttt{aa}$ 的个体。

## 参考代码

这里贴出调试时使用的代码，从开始想到满分一共花费了 $60$ 分钟，还是太慢了。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int P=22,Q=15;

char query(int k);
void cross(int i, int j);

vector<string>guess(int n){
	vector<string>res;
	vector<char>perf;
	int tot=n,aa=-1;
	for(int i=1;i<=n;++i)perf.push_back(query(i));
	for(int i=1;i<=n;++i)res.push_back("X");
	for(int i=0;i<n;++i){
		if(perf[i]=='a'){ aa=i+1; res[i]="aa"; }
	} if(aa==-1){
		for(int i=1;i<=n;i+=2){
			for(int j=1;j<=Q;++j){
				cross(i,i+1); ++tot;
				if(query(tot)=='a'){
					aa=tot; break;
				}
			} if(aa!=-1){ res[i-1]=res[i]="Aa"; break; }
			int tmp=tot; res[i-1]=res[i]="AA";
			for(int j=1,k=tmp;j<=Q;++j){
				cross(i,k-j+1); ++tot;
				if(query(tot)=='a'){
					aa=tot; break;
				}
			} if(aa!=-1){ res[i-1]="Aa"; break; }
			for(int j=1,k=tmp;j<=Q;++j){
				cross(i+1,k-j+1); ++tot;
				if(query(tot)=='a'){
					aa=tot; break;
				}
			} if(aa!=-1){ res[i]="Aa"; break; }
		}
	} for(int i=0;i<n;++i){
		if(res[i]!="X")continue;
		for(int j=1;j<=P;++j){
			cross(aa,i+1); ++tot;
			if(query(tot)=='a'){ res[i]="Aa"; break; }
		} if(res[i]=="X")res[i]="AA";
	} return res;
}

mt19937_64 rnd(time(NULL));
vector<string>Ans;

signed main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr); cout.tie(nullptr);
	int n; cin>>n; Ans.push_back("6");
	for(int i=1;i<=n;++i){
		string Str; cin>>Str; Ans.push_back(Str);
	} vector<string>pa=guess(n);
	for(int i=0;i<n;++i)cout<<pa[i]<<" "; cout<<'\n';
	return 0;
}

char query(int k){
	return Ans[k][0];
}

void cross(int i,int j){
	int X=rnd()%2,Y=rnd()%2;
	string _x=Ans[i],_y=Ans[j];
	char _X=_x[X],_Y=_y[Y];
	string res=""; res+=_X; res+=_Y;
	if(res=="aA")res="Aa";
	Ans.push_back(res);
}
```
