观前提示：建议进文章页面获得更好的阅读体验。  

模拟赛 T4 赛后没看题解自己调出来的，写篇题解纪念一下。    

这篇题解的换根 dp 自己觉得说是如换，且可能比较麻烦。  
## 第一步
目标：**求每个点为根时的胜负**。

这里指的是只看一棵树时，从每个点开始先手是否必胜。    

下文必胜或必败指的是先手。  

首先要发现，如果一个点接下来能走的地方有至少一个必败，那么这个点就必胜，否则这个点必败。  

具体的，前者可以前往必败的那个点，这样对面就成了必败的先手。  
### 第一小步
目标：**求以点 $1$ 为根，每个点只能往深处走时的胜负**。    

最容易的一种情况，直接深搜，然后看儿子中是否有必败。    
$f_i$ 表示这种情况的胜负，$f_i=1$ 表示必胜，$f_i=0$ 表示必败。  
```cpp
void dfs1(int t){
	for(auto i:v[t]){
		if(fa[t]==i) continue;
		fa[i]=t;ss[t]++;//这里顺便记录了每个节点儿子数量
		dfs(i);
		if(!f[i]) f[t]=1;//如果儿子必败，这个点必胜
	}
}
```
### 第二小步
目标：**求以当前点为根时的胜负**。  

进一步地，我们可以引入 $fc_i$ 表示点 $i$ 接下来的选择中有多少点是必胜点。这里的选择指包括指向父亲的所有出边。  

如果这个值与选择的数量相同，说明接下来走不到必败点，这个点自然必败。否则这个点就必胜。  

引入 $fu_i$ 表示点 $i$ 的父亲的必胜情况，注意这里不能往回走到点 $i$。用上面的方法判断即可。  

然后自然可以算出当前点为根时的胜负了，具体看代码。  

```cpp
void dfs2(int t){
	if(t>1){
        fu[t]=((fc[fa[t]]-f[t])<(v[fa[t]].size()-1));
        //(fc[fa[t]]-f[t]) 即这个点的父亲的选择中的必胜点数量
        //(v[fa[t]].size()-1) 即这个点的父亲的选择的数量
        //注意要扣掉 t 这个点的信息
    }
	fc[t]=fu[t];
	for(auto i:v[t]){
		if(fa[t]==i) continue;
		fc[t]+=f[i];
	}//统计 fc[t]，就是把父亲和儿子的合起来
	for(auto i:v[t]){
		if(fa[t]==i) continue;
		dfs2(i);
	}//继续往下搜
}
```
## 第二步
目标：**求每个点为根时，这棵树有几个点向下一个平行宇宙连边可能改变这个点的胜负**。  

首先看什么类型的点向外连什么类型的点可以改变这个点的胜负。  

- 如果从必胜点连向必胜点，由于这个点的选择已经有过必败点，所以胜负不会改变。  

- 如果从必胜点连向必败点，由于这个点的选择已经有过必败点，所以胜负不会改变。  

- 如果从必败点连向必胜点，这个点的选择中还是没有必败点，所以还是必败，胜负不会改变。  

- 如果从必败点连向必败点，这个点的选择中出现了必败点，这个点会变为必胜点，胜负改变。  

所以得出结论，必败点连向必败点才会改变这个点的胜负。  

那么一直到根节点呢？还是要一个一个算，具体看下面。  
### 第一小步
目标：**求以点 $1$ 为根，每个点只能往深处走时，子树有几个点向外连可以改变最上面点的胜负**。

设 $F_i$ 为标题这个值，注意这里区分大小写。  

那么首先如果点 $t$ 必败，那么可以造成贡献。  

考虑点 $t$ 的每个儿子 $i$ 如果胜负改变，是否会对点 $t$ 造成影响。   

容易得到，没改变前，儿子中的必胜点数量是 $ct=fc_t-fu_t$，而选择数 $S$ 为儿子总数量。    

- 如果点 $i$ 原先是必败点，那么必胜点数量成为 $ct+1$，如果 $ct+1=S$，改变后点 $t$ 的选择变得没有必败点，胜负改变。  

- 如果点 $i$ 原本是必胜点，那么必胜点数量变为 $ct-1$，如果 $ct=S$，改变后点 $t$ 的选择变得有必败点，胜负改变。  

据此，我们可以写下第三个深搜。  

```cpp
void dfs3(int t){
	if(!f[t]) F[t]++;
    //这个点必败的贡献
	int ct=fc[t]-fu[t];
    //选择中必胜点数量
	int S=ss[t];
    //选择数，前面求过
	for(auto i:v[t]){
		if(i==fa[t]) continue;
		dfs3(i);//注意这里要先递归
		if(f[i]){
			if(ct==S) F[t]+=F[i];
            //i 原先是必胜，改变后 t 的选择中有了必败
		}else{
			if(ct+1==S) F[t]+=F[i];
            //i 原先是必败，改变后 t 的选择中没有了必败
		}
	}
}
```
### 第二小步
目标：求**以当前点为根，整棵树有几个点向外连可以改变根节点的胜负**。

在这之前先求出 $fal_i$ 表示以点 $i$ 为根是否必胜，前面讲过。  

最难的也是最后一个深搜。  

设 $Fl_i$ 为上面标题的值。  

设 $Fu_i$ 为这个点表示点 $i$ 的父亲可以走到的点中有几个向外连可以改变父亲的胜负，注意这里不能往回走到点 $i$。  

先考虑求出 $Fl_t$，这里要用到 $Fu_t$ 但是后文再说。 

容易得到，没改变前，出边中的必胜点数量是 $ct=fc_t$，而选择数 $S$ 为出边数量。  

那么可以仿照上一个搜索的方法，就是往父亲走的时候要修改一下，贡献是 $Fu_t$。  

接下来考虑用 $t$ 的信息求出它儿子 $i$ 的 $Fu_i$。  

- 如果点 $i$ 是必胜点，上文提到的 $ct$ 与 $S$ 同时减一，相当于没影响，直接把 $Fl_t$ 加进去。  

- 如果点 $i$ 是必败点，上文提到的 $S$ 减一，有影响了，要按照类似的方式重新算一遍。  

但还有要注意的点：  

1. 如果 $Fl_t$ 中把儿子 $i$ 的贡献算进去了，儿子 $i$ 那边要扣掉。  

2. 这种情况下，点 $t$ 的胜负要按照全文的计算方式重新算一遍。  

```cpp
void dfs4(int t){
	int ct=fc[t];
    //选择中必胜点数量
	int S=v[t].size();
    //选择数即出边数量
	int uut=0;
    //对于儿子是必败点的要再算
    //下面循环的部分和上一个搜索相似
	for(auto i:v[t]){
		if(i==fa[t]){
			if(fu[t]){
				if(ct==S) Fl[t]+=Fu[t];
				if(ct==S-1) uut+=Fu[t];
			}else{
				if(ct+1==S) Fl[t]+=Fu[t];
				if(ct+1==S-1) uut+=Fu[t];
			}
		}else{
			if(f[i]){
				if(ct==S) Fl[t]+=F[i],Fu[i]-=F[i];
                //儿子在贡献里，由于在 Fu[i] 的定义中 t 没法去 i，所以儿子那要扣掉
				if(ct==S-1) uut+=F[i];
			}else{
				if(ct+1==S) Fl[t]+=F[i];
				if(ct+1==S-1) uut+=F[i],Fu[i]-=F[i];
                //与上面同理
			}
		}
	}
	for(auto i:v[t]){
		if(i==fa[t]) continue;
		if(f[i]){Fu[i]+=Fl[t];}
		else{Fu[i]+=uut;}
        //按题解说的加进去
		if((fc[t]-f[i])>=(v[t].size()-1)) Fu[i]++;
        //这个条件就是 t 在没法去 i 时是否必败
		dfs4(i);
	}
	if(!fal[t]) Fl[t]++;
    //这个点必败的贡献，放在最后更新方便一些
}
```
## 第三步
目标：**计算 $d=1$ 的情况**。

这里说的点 $1$ 是 $P_1^0$。  

首先看不改变点 $1$ 胜负的连边： 

1. 前面求的那 $Fl_1$ 个点，但是连向了必胜点。  
2. 前面求的那 $Fl_1$ 以外的点连向任一点。  

改变点 $1$ 胜负的连边自然只有：

1. 前面求的那 $Fl_1$ 个点，连向了必败点。

设 $oans_{0/1}$ 为初始树上以某个点为根必败或必胜的点数量，那么就可以求出不改变和改变胜负的连边方案数。  

前者是 $Fl_1\times oans_1+(n-Fl_1)\times (oans_0+oans_1)$，后者是 $Fl_1\times oans_0$。  

根据点 $1$ 原本的状态输出其中一个，我们终于拿到了 $38$ 分！

代码放在最后。  
## 第四步
目标：完成本题。

接下来，设 $G_{i,0/1}$ 为考虑了 $i\sim d$ 个平行宇宙的所有连边方案后，产生的所有 $n^{2(d-i)}$ 中方案中在平行宇宙 $i$ 中的 $n^{2(d-i)+1}$ 个点中，有几个必败/必胜点。  

这个转移可以仿照上面的，有：  

- $G_{d,0}=oans_0$，$G_{d,1}=oans_1$。
- $G_{i,0}=p_{0,0}\times G_{i+1,0}+p_{1,0}\times G_{i+1,1}$。 
- $G_{i,1}=p_{0,1}\times G_{i+1,0}+p_{1,1}\times G_{i+1,1}$。 

对于树上的每个点 $j$，可以在递推前对系数 $p$ 做出如下更新：  
- 将 $p_{0,fal_j}$ 增加 $n-Fl_j$。
- 将 $p_{1,fal_j}$ 增加 $Fl_j+n-Fl_j=n$。
- 将 $p_{0,(1-fal_j)}$ 增加 $Fl_j$。

和前面的类似，只是把式子拆开了。  

然后我们就可以先做出一个 $O(n+d)$ 的算法。  

注意到这个柿子可以变为 $[G_{d,0},G_{d,1}]\times\begin{bmatrix}
 p_{0,0} & p_{0,1}\\
 p_{1,0} & p_{1,1}
\end{bmatrix}^{(d-1)}=[G_{1,0},G_{1,1}]$。 

然后我们可以矩阵快速幂过掉这题！  
### 代码
```cpp
#include<bits/stdc++.h>
#define CKE if(CHECK)
#define FRE if(FIL)
#define int long long
#define MX 200005
using namespace std;
const int mod=1000000007;int read();
int n,d,a,b,fa[MX],f[MX],fu[MX],fc[MX],fal[MX],F[MX],Fu[MX],Fl[MX];
vector<int> v[MX],oo[MX];int ss[MX];
void dfs1(int t){
	for(auto i:v[t]){
		if(fa[t]==i) continue;
		fa[i]=t;ss[t]++;
        //这里顺便记录了每个节点儿子数量和父亲
		dfs1(i);
		if(!f[i]) f[t]=1;
        //如果儿子必败，这个点必胜
	}
}
void dfs2(int t){
	if(t>1){
        fu[t]=((fc[fa[t]]-f[t])<(v[fa[t]].size()-1));
        //(fc[fa[t]]-f[t]) 即这个点的父亲的选择中的必胜点数量
        //(v[fa[t]].size()-1) 即这个点的父亲的选择的数量
        //注意要扣掉 f[t]
    }
	fc[t]=fu[t];
	for(auto i:v[t]){
		if(fa[t]==i) continue;
		fc[t]+=f[i];
	}//统计 fc[t]，就是把父亲和儿子的合起来
	for(auto i:v[t]){
		if(fa[t]==i) continue;
		dfs2(i);
	}//继续往下搜
}
void dfs3(int t){
	if(!f[t]) F[t]++;
    //这个点必败的贡献
	int ct=fc[t]-fu[t];
    //选择中必胜点数量
	int S=ss[t];
    //选择数，前面求过
	for(auto i:v[t]){
		if(i==fa[t]) continue;
		dfs3(i);//注意这里要先递归
		if(f[i]){
			if(ct==S) F[t]+=F[i];
            //i 原先是必胜，改变后 t 的选择中有了必败
		}else{
			if(ct+1==S) F[t]+=F[i];
            //i 原先是必败，改变后 t 的选择中没有了必败
		}
	}
}
void dfs4(int t){
	int ct=fc[t];
    //选择中必胜点数量
	int S=v[t].size();
    //选择数即出边数量
	int uut=0;
    //对于儿子是必败点的要再算
    //下面循环的部分和上一个搜索相似
	for(auto i:v[t]){
		if(i==fa[t]){
			if(fu[t]){
				if(ct==S) Fl[t]+=Fu[t];
				if(ct==S-1) uut+=Fu[t];
			}else{
				if(ct+1==S) Fl[t]+=Fu[t];
				if(ct+1==S-1) uut+=Fu[t];
			}
		}else{
			if(f[i]){
				if(ct==S) Fl[t]+=F[i],Fu[i]-=F[i];
                //儿子在贡献里，由于在 Fu[i] 的定义中 t 没法去 i，所以儿子那要扣掉
				if(ct==S-1) uut+=F[i];
			}else{
				if(ct+1==S) Fl[t]+=F[i];
				if(ct+1==S-1) uut+=F[i],Fu[i]-=F[i];
                //与上面同理
			}
		}
	}
	for(auto i:v[t]){
		if(i==fa[t]) continue;
		if(f[i]){Fu[i]+=Fl[t];}
		else{Fu[i]+=uut;}
        //按题解说的加进去
		if((fc[t]-f[i])>=(v[t].size()-1)) Fu[i]++;
        //这个条件就是 t 在没法去 i 时是否必败
		dfs4(i);
	}
	if(!fal[t]) Fl[t]++;
    //这个点必败的贡献，放在最后更新方便一些
}
int oans[10],pjz[10];
int lans[5],pxs[2][2],pys[2][2],pzs[2][2];
void Matrix(int cs){
    //矩阵快速幂，这里写的比较难看
	memcpy(pys,pxs,sizeof(pxs));cs--;
	while(cs){
		if(cs&1){
			pzs[0][0]=(pxs[0][0]*pys[0][0]+pxs[0][1]*pys[1][0])%mod;
			pzs[0][1]=(pxs[0][0]*pys[0][1]+pxs[0][1]*pys[1][1])%mod;
			pzs[1][0]=(pxs[1][0]*pys[0][0]+pxs[1][1]*pys[1][0])%mod;
			pzs[1][1]=(pxs[1][0]*pys[0][1]+pxs[1][1]*pys[1][1])%mod;
			memcpy(pxs,pzs,sizeof(pzs));
		}
		cs>>=1;
		pzs[0][0]=(pys[0][0]*pys[0][0]+pys[0][1]*pys[1][0])%mod;
		pzs[0][1]=(pys[0][0]*pys[0][1]+pys[0][1]*pys[1][1])%mod;
		pzs[1][0]=(pys[1][0]*pys[0][0]+pys[1][1]*pys[1][0])%mod;
		pzs[1][1]=(pys[1][0]*pys[0][1]+pys[1][1]*pys[1][1])%mod;
		memcpy(pys,pzs,sizeof(pzs));
	}
}
signed main(){
	n=read();d=read();
	for(int i=1;i<n;i++){
		a=read();b=read();
		v[a].push_back(b);
		v[b].push_back(a);
	}
    //四个深搜
	dfs1(1);
	dfs2(1);
	dfs3(1);
	for(int i=1;i<=n;i++) fal[i]=(fc[i]<v[i].size());
	dfs4(1);
    //计算系数和oans
	for(int i=1;i<=n;i++){
		oans[fal[i]]++;
		pxs[0][fal[i]]+=(n-Fl[i]);
		pxs[1][fal[i]]+=n;
		pxs[0][fal[i]^1]+=Fl[i];
		for(int ii=0;ii<2;ii++)
		for(int jj=0;jj<2;jj++)
			pxs[ii][jj]%=mod;
	}
	pjz[0]=oans[0],pjz[1]=oans[1];
	if(d>1){
        //矩阵快速幂
	    Matrix(d-1);
    	pjz[2]=pxs[0][0]*pjz[0]+pxs[1][0]*pjz[1];
    	pjz[3]=pxs[0][1]*pjz[0]+pxs[1][1]*pjz[1];
    	pjz[0]=pjz[2]%mod,pjz[1]=pjz[3]%mod;
	}
    //算最后一个
	lans[fal[1]]=(Fl[1]*pjz[1]+(n-Fl[1])*(pjz[0]+pjz[1]))%mod;
	lans[fal[1]^1]=(Fl[1]*pjz[0])%mod;
	cout<<lans[1];
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```
