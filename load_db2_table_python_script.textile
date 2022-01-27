import ibm_db_dbi as dbi
import pandas as pd

# Create Db2 connect string 
connString =  "DATABASE=" + 'DB0T'
connString += ";HOSTNAME=" + 'XXJHJH'
connString += ";PORT=" + '50882'
connString += ";PROTOCOL=TCPIP"
connString += ";UID=" + 'IDHHH'
connString += ";PWD=" + 'PASS#G'

try:
    db2_connection = dbi.connect(connString, '', '')
    
except Exception as ex:
    print("Connection not stablished successfully")
else:
    print("DB2 connection stablished successfully  ")
    
    db2_table = input("Enter your Table Name: ")
    
    db2_query = """ SELECT * FROM D878486."""+ db2_table + """ WITH UR; """
    
    print (db2_query)
    
    unload_dataFrame = pd.read_sql(sql=db2_query, con=db2_connection)
    
    print(unload_dataFrame)
    
print(db2_connection)

db2_connection.close()

print(db2_connection)