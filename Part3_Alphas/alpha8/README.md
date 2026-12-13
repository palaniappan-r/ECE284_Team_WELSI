# Alpha 8 - Fused processing element

After the poster presentation, we implemented a fused processing element (PE) at the professor’s suggestion. We folded it into [Alpha 1](../alpha1/) so the weight-stationary and output-stationary modes can share one multiply-accumulate datapath.

Both fused variants are in Alpha 1’s [`mac_tile.v`](../alpha1/hardware/verilog/mac_tile.v) and use its WS → OS → WS testbench. Alpha 1 defaults to the original PE. To run the first fused variant from [Alpha 1’s simulation directory](../alpha1/hardware/sim/), use the following commands.

```sh
iverilog -g2001 -DWELSI_PE_FUSED=1 -s core_tb -o fused.vvp -f filelist
vvp fused.vvp
```

Use `-DWELSI_PE_FUSED=2` for the second variant.
