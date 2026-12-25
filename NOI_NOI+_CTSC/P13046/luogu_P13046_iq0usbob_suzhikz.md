哇是为数不多几乎是自己思考出来的紫题。

我们先考虑 $d$ 和 $10$ 互质的情况。

考虑 dp，记 $f_i$ 表示以 $i$ 结尾的划分且上次划分能整除，$g_i$ 是不能整除。

显然 $O(n)$ 的转移，复杂度为 $O(n^2)$。

显然枚举位置无法优化?所以考虑优化转移。

记 $summ_i$ 表示开头到i的数字对 $D$ 取模的值，显然 $l$ 到 $r$ 中间的数字满足对 D 取模后为 0，当且仅当 $summ_r-summ_{l-1}\times10^{r-l+1}\equiv 0  \pmod d$。

然后移项后你就可以得到一个十分优美的柿子，然后你的转移就可以用一个桶来优化了。

放下这部分的暴力代码。

```cpp
		int kkk=0;
		for(int i=2;i<d;i++)if(__gcd(i,d)==1)kkk++;
		ni10=qpow(10,kkk,d);
//		cout<<"		"<<ni10<<endl;
		int book=0;
		for(int i=1;i<=n;i++){
			book=book*10+c[i]-'0';book%=d;
			summ[i]=book;col[i]=summ[i]*qpow(ni10,i,d)%d;
//			cout<<col[i]<<endl;
		}
//		cout<<endl;
		f[0]=1;
		for(int i=0;i<=n;i++){
			f[i]+=cntf[col[i]];g[i]+=sumcntg;
			g[i]-=cntg[col[i]];g[i]%=mod;g[i]+=mod;g[i]%=mod;
			cntf[col[i]]+=f[i]+g[i];cntf[col[i]]%=mod;
			cntg[col[i]]+=f[i];cntg[col[i]]%=mod;sumcntg+=f[i];sumcntg%=mod;
//			cout<<f[i]+g[i]<<endl;
		}
		cout<<(f[n]+g[n])%mod;
```

但是这个柿子会用到逆元，这就是我在开头要求互质的原因。

但是我们可以把 $D$ 拆分成和 10 互质的 $d_1$ 和另一部分不互质的 $d_2$，然后前面部分正常做。

注意到能否被 2 的某个次方整除只和末尾的几个数字有关，5 同理。

所以我们再记录下每个位置能不能成为结尾。

然后就能用和上面几乎一样的方法通过这题了。

注意一个位置对后面的比较近的位置需要重新判断整除。

放下代码。

```cpp
		char c[N];
		scanf("%s",c+1);n=strlen(c+1);
		read(d);
		for(int i=0;i<=n;i++)summ[i]=col[i]=f[i]=g[i]=ni10=sumcntg=0;
		memset(cntf,0,sizeof(cntf));memset(cntg,0,sizeof(cntg));
		int d2=0,d5=0,w2=1,w5=1;
		while(d%2==0)d2++,d/=2,w2*=2;
		while(d%5==0)d5++,d/=5,w5*=5; 
		int kkk=0;
		for(int i=2;i<d;i++)if(__gcd(i,d)==1)kkk++;
		ni10=qpow(10,kkk,d);
		int book=0;
		for(int i=1;i<=n;i++){
			book=book*10+c[i]-'0';book%=d;
			summ[i]=book;col[i]=summ[i]*qpow(ni10,i,d)%d;
		}
		for(int i=1;i<=n;i++){
			jie[i]=1;
			int book=0;
			for(int j=max(1ll,i-d2+1);j<=i;j++)book=book*10+c[j]-'0';
	//		cout<<jie[i]<<"      "<<book<<' '<<w2<<endl;
			if(book%w2!=0)jie[i]=0;
			book=0;
			for(int j=max(1ll,i-d5+1);j<=i;j++)book=book*10+c[j]-'0';
			if(book%w5!=0)jie[i]=0;
		}
		f[0]=1;
		for(int i=0;i<=n;i++){
	//		cout<<endl;
	//		cout<<f[i]<<' '<<g[i]<<endl;
	//		cout<<i<<endl;
			if(jie[i])f[i]+=cntf[col[i]],f[i]%=mod;
			g[i]+=sumcntg;
	//		cout<<g[i]<<endl;
			if(jie[i])g[i]-=cntg[col[i]];g[i]%=mod;g[i]+=mod;g[i]%=mod;
			cntf[col[i]]+=f[i]+g[i];cntf[col[i]]%=mod;
			cntg[col[i]]+=f[i];cntg[col[i]]%=mod;sumcntg+=f[i];sumcntg%=mod;
			int book=0;
			for(int j=i+1;j<=min(n,i+max(d2,d5));j++){
				book=book*10+c[j]-'0';
				if(col[i]==col[j]){
					if(jie[j])f[j]-=f[i]+g[i],f[j]%=mod,f[j]+=mod,f[j]%=mod;
					else g[j]-=f[i],g[j]%=mod,g[j]+=mod,g[j]%=mod;
				}else{
					g[j]-=f[i];g[j]+=mod;g[j]%=mod;
				}
	//			cout<<"		"<<w2<<' '<<w5<<endl;
	//			if(i==1&&j==3)
				if(col[i]==col[j]){
					if(book%w2==0&&book%w5==0){
						f[j]+=f[i]+g[i];f[j]%=mod;
					}else{
						g[j]+=f[i];g[j]%=mod;
					}
				}else{
					g[j]+=f[i];g[j]%=mod;
				}
			}
	//		cout<<f[i]<<' '<<g[i]<<endl;
		}
		cout<<"Case #"<<++cas<<": "<<(f[n]+g[n])%mod<<'\n';
```
