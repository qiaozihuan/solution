先考虑第二种操作，显然不可能交换两个相同颜色的瓷砖，否则一定不优。假设当前正在交换的颜色是 $\text{M}$，则必然进行若干次与 $\text{G}$ 交换。最终的结果就是以两点间曼哈顿距离倍的 $S$ 的代价交换两点的颜色。当然也可以直接翻转两点的颜色，代价为 $2F$。取这两者的较小值一定是好的。

建图，左边表示原先为 $\text{M}$，要变成 $\text{G}$ 的点，右边表示原先为 $\text{G}$，要变成 $\text{M}$ 的点，左部点 $l$ 向右部点 $r$ 建流量为 $1$，费用 $\min\{S*\operatorname{dis}(l,r),2F\}$ 的边，源点向左部点、右部点向汇点分别连流量 $1$ 费用 $0$ 的边然后跑费用流，求出的最小费用加上没匹配的左部点的数量乘 $F$ 就是答案。

如果两个点匹配的时候使用的是 $2F$ 的代价，相当于不匹配然后最后分别用一个 $F$ 的代价。

    constexpr int N=20,V=110;
    char A[N][N],B[N][N];
    int main()
    {
    	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    	multitest([&](int tc[[maybe_unused]])
    	{
    		int n,m,f,s;
    		cin>>n>>m>>f>>s;
    		for(int i=1;i<=n;i++)
    			for(int j=1;j<=m;j++)
    				cin>>A[i][j];
    		for(int i=1;i<=n;i++)
    			for(int j=1;j<=m;j++)
    				cin>>B[i][j];
    		auto id=[&](int x,int y){return (x-1)*m+y;};
    		mcmf_graph<ll>G(n*m*2);
    		G.s=G.new_vtx();
    		G.t=G.new_vtx();
    		auto dis=[&](int x1,int y1,int x2,int y2)
    		{
    			return abs(x1-x2)+abs(y1-y2);
    		};
    		for(int i=1;i<=n;i++)
    			for(int j=1;j<=m;j++)
    				if(A[i][j]=='M'&&B[i][j]=='G')
    					for(int k=1;k<=n;k++)
    						for(int l=1;l<=m;l++)
    							if(A[k][l]=='G'&&B[k][l]=='M')
    								G.link(id(i,j),id(k,l),1,min(dis(i,j,k,l)*s,f*2));
    		for(int i=1;i<=n;i++)
    			for(int j=1;j<=m;j++)
    				if(A[i][j]=='M'&&B[i][j]=='G')G.link(G.s,id(i,j),1,0);
    				else if(A[i][j]=='G'&&B[i][j]=='M')G.link(id(i,j),G.t,1,0);
    		int cnt=0;
    		for(int i=1;i<=n;i++)
    			for(int j=1;j<=m;j++)
    				if(A[i][j]==B[i][j])cnt++;
    		auto [flow,cost]=G.mcmf();
    		cout<<format("Case #{}: {}\n",tc,(n*m-cnt-flow*2)*f+cost);
    	});
    	return 0;
    }
