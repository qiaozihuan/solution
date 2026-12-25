本来以为可以线段树优化建图跑 flow，可是后来发现有一个致命硬伤：配对极大并不等于配对最大，只得严肃学习题解做法。

首先考虑 $T=1$ 的情况，我们发现最优情况一定是极大的，我们于是非常可以 dp，记 $f_{i,j}$ 表示考虑前 $i$ 个 `H`，前 $j$ 个 `G` 时的最优解，类似于最长公共子序列的 dp，我们转移时枚举 $i,j$ 的匹配状况即可。
```
inline bool check(int i,int j){
	return (abs(x[hi[i]]-x[gi[j]])<=k);
}
void Sub1(){
    int ans=0;
    for(int i=1;i<=n;i++)ans+=y[i];
	for(int i=1;i<=ch;i++)for(int j=1;j<=cg;j++){
		f[i][j]=max(f[i-1][j],f[i][j-1]);
		if(check(i,j))chkmax(f[i][j],f[i-1][j-1]+y[hi[i]]+y[gi[j]]);
	}
	printf("%d\n",ans-f[ch][cg]);
}
```
然后考虑 $T=2$ 的情况。我们思考如何刻画极大的条件，我们考虑处理出来一个状态上一个未匹配的 `H` / `G` 牛，状态数是 $O(n^3)$ 的，非常不牛。

于是我们直接去掉第三维，只记录哪种牛失配了，记 $f_{i,j,0/1}$ 为考虑前 $i$ 个 `H`，前 $j$ 个 `G` 时，且存在 `H` / `G` 未参与匹配时的最优解。

转移考虑两个事情，一个是我们不转换第三维状态，我们可以同时匹配 $i$,$j$，也可以在 `H` 未参与匹配的时候添加一个额外的 `H`，或者 `G` 未参与匹配的时候添加一个额外的 `G`。

如果想要转换第三维状态，我们其实需要一直匹配，直到摆脱当前未匹配的 `H` / `G` 的限制，于是我们记录每个 `H` 下一个匹配不到的 `G`，转移的时候我们直接让中间的依次匹配，然后我们还需要考虑这样匹配是否合法，我们再记录一个 $h_{i,j}$ 表示令 $(i,j),(i+1,j+1)\cdots(i+k,j+k)$ 依次匹配合法时最大的 $k$，显然可以前缀和优化到 $O(n^2)$，转移时判断和 $h_{i,j}$ 的大小关系即可知道是否合法。

时间复杂度 $O(n^2)$。
```
int nxtG[N],nxtH[N];
int g[N][N][2],h[N][N];
void Sub2(){
	for(int i=1,j=1;i<=ch;i++){
		while((j<=cg)&&(check(i,j)||(x[gi[j]]<x[hi[i]])))j++;
		nxtG[i]=j;
	}
	for(int i=1,j=1;j<=cg;j++){
		while((i<=ch)&&(check(i,j)||(x[hi[i]]<x[gi[j]])))i++;
		nxtH[j]=i;
	}
	nxtH[0]=nxtG[0]=1;
	
	for(int i=ch;i;i--)for(int j=cg;j;j--)
		if(check(i,j))h[i][j]=h[i+1][j+1]+1;
	
	memset(g,-0x3f,sizeof g);
	g[0][0][0]=g[0][0][1]=0;
	for(int i=0;i<=ch;i++)for(int j=0;j<=cg;j++){
		int tmp;
		tmp=max(nxtG[i]-j-1,0);
		if(i+tmp<=ch && h[i+1][j+1]>=tmp)chkmax(g[i+tmp][j+tmp][1],g[i][j][0]);
		tmp=max(nxtH[j]-i-1,0);
		if(j+tmp<=cg && h[i+1][j+1]>=tmp)chkmax(g[i+tmp][j+tmp][0],g[i][j][1]);
	
		if(i<ch)chkmax(g[i+1][j][0],g[i][j][0]+y[hi[i+1]]);
		if(j<cg)chkmax(g[i][j+1][1],g[i][j][1]+y[gi[j+1]]);
		if(i<ch && j<cg && check(i+1,j+1)){
			chkmax(g[i+1][j+1][0],g[i][j][0]);
			chkmax(g[i+1][j+1][1],g[i][j][1]);
		}
	}
	printf("%d\n",max(g[ch][cg][0],g[ch][cg][1]));
}
int main(){
	o=read(),n=read(),k=read();
	for(int i=1;i<=n;i++)b[i]=getc(),x[i]=read(),y[i]=read();
	for(int i=1;i<=n;i++){
		if(b[i]=='H')hi[++ch]=i;
		if(b[i]=='G')gi[++cg]=i;
	}
	if(o==1)Sub1();
	if(o==2)Sub2();
	return 0;
}
```
