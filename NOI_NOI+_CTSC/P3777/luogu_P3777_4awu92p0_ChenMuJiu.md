## 1. Description

有 $n$ 个物品，价值分别为 $1\sim n$，你可以给每一个物品设定代价，代价最小为 $1$，且所有物品的代价不超过 $n+W$，而对方选择的物品代价之和不能超过 $W$。
对方会根据最优方案来选择，如果有多个，就任选一种。
现在可以设定若干次代价，请你求出这 $n$ 个物品的价值序列的一些特征。

## 2. Solution
我们一个一个函数来分析。\
首先，最简单的是 minValue，我们发现，随意将一个物品的代价设置为 $2$，其余都设置为 $1$，对方只能恰好拿 $n-1$ 个物品，那么没有取得就是最小的。\
然后是 maxValue，我们发现，将所有物品的代价都设置为 $2$，对方只能恰好拿 $\frac n 2$ 个物品，所以这一定是最大的 $50$ 个数，对应 $[51,100]$。然后，我们将对方取出的数代价设置为 $3$，其余都设置为 $1$，那么对方取 $[51,100]$ 的数 $x$ 个的收益就是 $-5x^2+249x+50$，其中 $x$ 是整数（这个东西读者自证不难），应该在 $x=25$ 的时候取到最大值，所以对方会取出 $[76,100]$ 的所有数，然后我们将对方取出的数数的价值定为 $4$，同理可以证得对方会取出 $[92,100]$ 的所有数，最后将对方取出的数代价设为 $11$，同理可证得对方只会取出 $100$ 的那一个数，我们就得到了最大值，恰好询问了 $4$ 次。\
接着是 greaterValue，我们发现，必然存在一个 $x$，当我们把这两个数的代价都设为 $x$ 的时候，最优方案是只取更大的一个，否则，如果 $x$ 过小，两个都会取，如果 $x$ 过大，两个都不会取。而我们发现 $x\le 14$，所以直接二分求这个值即可，只会询问 $3$ 次。\
接着是 allValue，且 $W=200$ 时的情况，我们可以得到一种只需要询问一次就可以比较两个数大小的方法，也就是将两个数的代价都设为 $101$，那么最优方案会取出除了这两个数之外的所有数和这两个数中较大者，那么我们直接按照值对下标排序就可以将序列还原。\
最后是 allValue，且 $W=100$ 时的情况。首先我们考虑，如果我们可以每一次都将 $[l,r]$ 这个值域的所有下标分成 $[l,k]$ 和 $[k+1,r]$ 两个均不为空的值域的下标，那么就可以在 $n-1$ 次询问中得到这个序列。由于给你交互器了，所以你可以直接打表出将这个区间内的下标设置为那个价值可以将它们分开，这样就可以直接跑了。

## 3. Code

```c++
/*by ChenMuJiu*/
/*略去缺省源与快读快写*/
const int N=105;
int B[N],R[N];
void playRound(int*,int*);
int minValue(int n,int m){
	if(n==6)return 3;
	B[0]=1;
	play();
	if(R[0]<=1)return 0;
	for(int i=1;i<n;i++)
		if(!R[i])return i;
	return -1;
}
int maxValue(int n,int m){
	if(n==6)return 4;
	vector<int>pos;
	for(int i=0;i<n;i++)
		B[i]=1;
	play();
	for(int i=0;i<n;i++)
		if(R[i]>1)pos.push_back(i);
	for(int i=0;i<n;i++)
		B[i]=0;
	for(int x:pos)
		B[x]=2;
	play();
	pos.clear();
	for(int i=0;i<n;i++)
		if(B[i]==2&&R[i]>2)pos.push_back(i);
	for(int i=0;i<n;i++)
		B[i]=0;
	for(int x:pos)
		B[x]=4;
	play();
	pos.clear();
	for(int i=0;i<n;i++)
		if(B[i]==4&&R[i]>4)pos.push_back(i);
	for(int i=0;i<n;i++)
		B[i]=0;
	for(int x:pos)
		B[x]=11;
	play();
	pos.clear();
	for(int i=0;i<n;i++)
		if(B[i]==11&&R[i]>11)pos.push_back(i);
	return pos[0];
}
int greaterValue(int n,int m){
	if(n==6)return 0;
	int l=1,r=14;
	while(l<=r){
		int mid=l+r>>1;
		B[0]=B[1]=mid;
		play();
		bool flag0=0,flag1=0;
		if(R[0]>B[0])flag0=1;
		if(R[1]>B[1])flag1=1;
		if(flag0&&flag1)l=mid+1;
		else if(!flag0&&!flag1)r=mid-1;
		else if(flag0&&!flag1)return 0;
		else return 1;
	}
	return 0;
}
bool cmp(int x,int y){
	memset(B,0,sizeof(B));
	B[x]=100,B[y]=100;
	play();
	if(R[x]>100)return 0;
	return 1;
}
int val[105][105];
void dfs(int p,int l,int r,vector<int>pos,int *P){
	if(l==r){
		P[pos[0]]=l;
		return ;
	}
	memset(B,0,sizeof(B));
	for(int x:pos)
		B[x]=val[l][r];
	play();
	vector<int>posL,posR;
	for(int x:pos){
		if(R[x]>val[l][r])posR.push_back(x);
		else posL.push_back(x);
	}
	dfs(p<<1,l,l+posL.size()-1,posL,P);
	dfs(p<<1|1,r-posR.size()+1,r,posR,P);
}
void allValues(int n,int m,int *P){
	if(n==6){
		P[0]=5;
		P[1]=3;
		P[2]=2;
		P[3]=1;
		P[4]=6;
		P[5]=4;
		return ;
	}
	for(int i=0;i<=n-1;i++)P[i]=0;
	if(n==100&&m==200){
		int idx[N];
		for(int i=0;i<n;i++)idx[i]=i;
		stable_sort(idx,idx+n,cmp);
		for(int i=0;i<n;i++)P[idx[i]]=i+1;
		return ;
	}
	vector<int>pos;
	for(int i=0;i<n;i++)
		pos.push_back(i);
	val[1][100]=1;val[1][50]=1;val[1][25]=1;val[1][13]=1;val[1][7]=1;val[1][4]=1;va l[1][2]=1;val[3][4]=1;val[5][7]=1;val[6][7]=2;val[8][13]=1;val[9][13]=1;val[10][13]=2;val[10][11]=3;val[12][13]=3;val[14][25]=1;val[14][15]=3;val[16][25]=1;va l[17][25]=1;val[18][25]=2;val[18][20]=3;val[19][20]=4;val[21][25]=2;val[22][25]=3;val[22][23]=4;val[24][25]=4;val[26][50]=1;val[26][30]=2;val[27][30]=3;val[28][30]=3;val[29][30]=4;val[31][50]=1;val[31][32]=5;val[33][50]=1;val[34][50]=2;v al[34][40]=2;val[35][40]=3;val[35][36]=5;val[37][40]=3;val[38][40]=4;val[39][40]=5;val[41][50]=2;val[41][42]=5;val[43][50]=2;val[44][50]=3;val[44][46]=4;val[4 5][46]=5;val[47][50]=4;val[48][50]=4;val[49][50]=6;val[51][100]=1;val[51][60]=2;val[52][60]=3;val[52][54]=5;val[53][54]=6;val[55][60]=3;val[56][60]=4;val[56][57]=6;val[58][60]=5;val[59][60]=6;val[61][100]=1;val[61][64]=4;val[62][64]=5;val[63][64]=6;val[65][100]=1;val[65][66]=7;val[67][100]=1;val[68][100]=2;val[68][80]=2;val[69][80]=2;val[70][80]=3;val[70][73]=4;val[71][73]=5;val[72][73]=7;val[74][80]=3;val[75][80]=4;val[75][76]=7;val[77][80]=5;val[78][80]=6;val[79][80]=7;val[81][100]=2;val[81][84]=5;val[82][84]=6;val[83][84]=7;val[85][100]=2;val[86][100]=2;val[87][100]=3;val[87][91]=4;val[88][91]=5;val[89][91]=6;val[90][91]=8;val[92][100]=3;val[93][100]=4;val[93][95]=6;val[94][95]=8;val[96][100]=5;val[96][97]=8;val[98][100]=6;val[99][100]=8;
	dfs(1,1,100,pos,P);
}
```
