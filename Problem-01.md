while IFS=, read -r order_id symbol rest; do
if [[ "$symbol" == "TSLA" || "$symbol" == '"TSLA"' ]]; then
order_id="${order_id//\"/}" # remove quotes if any
curl -s "https://example.com/api/$order_id" >> ./output.txt
echo "" >> ./output.txt 
fi
done < orders.csv
