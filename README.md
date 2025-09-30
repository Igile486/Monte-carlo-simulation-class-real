# Monte-carlo-simulation-class-real

class get_stock2:
    def __init__(self,ticker,start,end,num_simulation):
        self.ticker=ticker
        self.start= start
        self.end=end
        self.num_simulation= num_simulation
        self.stock_data = None
        self.mean = None
        self.sd = None

    def Download_stock(self):
        stock_data= y.download(tickers=self.ticker,start=self.start,end=self.end, auto_adjust=False)
        stock_data['percentage return']=stock_data['Adj Close'].pct_change()
        stock_data=stock_data.dropna()
        self.mean=stock_data['percentage return'].mean()
        self.sd=stock_data['percentage return'].std()
        self.stock_data=stock_data

        print(stock_data.tail(5))

        print(f'the mean return of the stock is {self.mean} with a volatility of {self.sd}')
        return stock_data
    
    def simul(self):

        Evolution=rd.normalvariate(mu=self.mean,sigma=self.sd)

        Futuredays=np.zeros(1000)

        for i in range(len(Futuredays)-1):
            Futuredays[i]= Evolution
            Evolution=rd.normalvariate(mu=self.mean,sigma=self.sd)

        values_future= np.zeros(len(Futuredays))
        values_future[0]=self.stock_data['Adj Close'].iloc[-1]

        for i in range (1,len(values_future)):
            values_future[i]=values_future[i-1]*(1+Futuredays[i-1])

        return values_future
    

    def display(self):
        for i in range (self.num_simulation):
            plt.plot(self.simul())
        plt.xlabel('number of days in the future')
        plt.ylabel('price of the stock')
        plt.title(f'evolution over {len(self.simul())} days of the stock')
    
