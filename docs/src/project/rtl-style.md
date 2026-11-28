# SystemVerilog RTL style

Follow the [lowRISC Verilog style guide][lowrisc-verilog] for Craton RTL.
[IEEE 1800][systemverilog] defines the language syntax and semantics.

- Use `lower_snake_case` for module and signal names, `_i` and `_o` for input and output ports, and `_n` for active-low signals.
  Use `clk_i` for the clock and `rst_ni` for an active-low reset.
- Use `_d` for a register’s next value and `_q` for its current value.
  Update registers in `always_ff` with nonblocking assignments (`<=`).
- Use `assign` for simple combinational expressions.
  In `always_comb`, use blocking assignments (`=`) and assign each output on every path to avoid inferring latches.
- Isolate target-specific cells behind wrappers.
  Follow the `tc_*` naming used by [PULP’s generic technology cells][tech-cells], such as `tc_sram` and `tc_clk_gating`.

## Example

The register clears when `rst_ni` goes low, captures `value_i` on a rising clock edge with `write_i` high, and otherwise holds its value.

```systemverilog
module craton_control_reg_example (
  input  logic clk_i,
  input  logic rst_ni,
  input  logic write_i,
  input  logic value_i,
  output logic value_o
);
  logic value_d;
  logic value_q;

  assign value_d = write_i ? value_i : value_q;
  assign value_o = value_q;

  always_ff @(posedge clk_i or negedge rst_ni) begin
    if (!rst_ni) begin
      value_q <= 1'b0;
    end else begin
      value_q <= value_d;
    end
  end
endmodule
```

You can use [Verible][verible] to lint and format SystemVerilog locally.

{{#include ../refs.md}}
